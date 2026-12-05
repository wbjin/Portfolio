---
title: "The Problem With Page Tables"
description: "A deep dive into the IOMMU address translation code"
publishDate: "December 2026"
tags: ["personal", "C++"]
---

<a href="https://github.com/wbjin/pgtable-sim">
  <img
    src="/github-mark-white.svg"
    alt="GitHub"
    class="w-20 h-20"
    style="filter: brightness(0) invert(1);"
  />
</a>

In my undergrad operating systems class, I was taught the historical
progression of virtual to physical address translation techniques. Starting
from physical addressing, we moved on to base and bounds where the virtual to
physical address mapping was linear with one big continuous chunk of physical
memory backing the virtual address. Then we had segmentation where we split up
one large contiguous chunks to several variable sized smaller chunks for
different purposes like instructions, data, heap, stack, and so on. Then we
moved on to paging where physical memory was split into same sized pages and
virtual pages were mapped to physical pages. Finally, we had the multilevel
page table which extended paging to larger address spaces and better support
for sparse address spaces. Each new technique was motivated by a shortcoming of
its ancestors. However, ever since the introduction of multilevel paging in
around the 1970s (the earliest system I know that used multilevel paging is
Multics), there has not been a drastically new translation technique. Sure
there have been advancements like huge pages or nested page tables with
hypervisors, but to me these are simply feature extensions of multilevel
paging.

Over the summer, I worked on `io-pgtable` code fairly intimately. One of the
problems I was trying to solve was an excessive number of empty page tables. An
"empty" page table is a page table that is allocated but doesn't contain any
mappings. Lets walk through how this can happen.

<a
    target="_blank" rel="noopener noreferrer">
  <img
    src="/pgtable/leaf-mapping.png"
  />
</a>

Consider a 3 level page table. Typically, the first level (L0) page table is
already allocated when a translation domain is created. However, as you
subsequently traverse the tree, new page tables may need to be allocated. In
the case of a 4 KiB mapping in a new domain, the second level (L1) page table
and the third and terminal level (L2) page tables need to be allocated. Then,
the actually mapping from virtual page to physical page can be created in a
leaf mapping in the L2 table.

Now, when this leaf mapping is unmapped, these page tables remain allocated.
The L2 table no longer has any mappings in it and is thus considered "empty".
The code that implements this mapping and unmapping  is `arm_lpae_map_pages`
and `arm_lpae_unmap_pages` (LPAE stands for Large Physical Addressing
Extension) and these interfaces are specifically for the ARM VMSA PTE formats.
You may be wondering why these page tables remain alloacted. There are several
valid reasons for this.
1. Hard synchronization problem. When page tables need to be allocated, it can
be done safely by atomically switching out the parent's PTE with a `cmpxchg`.
Thus, even if concurrent threads decide to allocate a next level page table,
only one "wins" and the other simply frees its page table and uses the page
table that the "winner" allocated. This is not as simple when freeing empty
page tables. Consider the scenario where thread A wants to free a L2 page
table. It is very hard to know with certainty that noone else will access the
table when you free it. A first removes the pointer from the parent L1 page
tables entry. However, thread B has already followed that pointer and is about
to access the page table. I do not know of a way to fix this problem without an
elaborate locking scheme.
2. Invalidation of walk cache. IOMMUs typically have a "walk cache" that
contain references to intermediate page tables. This is to speed up page
table walks in case of TLB misses. Thus, before freeing a page table, you must
also invalidate this walk cache entry so that the hardware PTW engine does not
access freed memory. This adds latency to the unmap API which leads into my
next point
3. Hyrum's Law. The logical place to insert the logic to free allocated page
tables is in the unmap path. However, we can observe Hyrum's law at work
here as indeed, every observable behavior of an abstraction is depended
upon by somone. It turns out that some of the users of the IOMMU APIs depende
on fast unmaps. For example, many network drivers map a page for every packet
and subsequently unmap the page, thus depending on the latency of unmap. Even
though there is no guarantee on unmap latency in the API contract, the
dependency on this behavior makes it hard to add additional overhead like
freeing a page table and flushing the relevant walk cache entries.

There are some very narrow cases where empty page tables are freed. The first
is when a translation domain is freed. All the tables in that domain will be
freed with the `__arm_lpae_free_pgtable` function. In my experience, this
rarely happens as a domain is typically tied with a peripheral device and
remains allocated throughout the lifetime of the kernel. The second is when an
unmap spans an entire child page table. All this is to say that the conditions
of page tables being freed, rarely ever happens. The callers of the API need to
be very deliberate about the addresses that they are mapping.

<a
    target="_blank" rel="noopener noreferrer">
  <img
    src="/pgtable/table-spanning-unmap.png"
  />
</a>

The IOMMU API contract is that there cannot be any concurrent map or unmaps to
the same IOVA range. This means that if there is an unmap that spans an entire
page table, for example unmapping 2MiB, it is not our responsiblity, to care
about whether or not there are any concurrent accesses to the L2 table that is
being freed. This is explicitly different from challenge 1 that I mentioned
above. It is allowed for concurrent map or unmaps to happen on different IOVA
ranges, for example an unmapping to the first and second leaf entry in the L2
table.

That being said, are these empty page tables really a problem? So what if a
couple pages are sitting around in memory not being used? To answer these
questions, I went down the rabbit hole of address translation. Enough
introduction, here is where the actual content begins.

## So how bad can it get?

Pretend you are a malicious actor. If all you had was access to the IOMMU APIs
`iommu_map` and `iommu_unmap`, how would you do the most damage to a system. It
turns out, it's not too hard to do some serious damage.

We previously discussed how a single 4KiB mapping can lead to the allocation of
more page tables. Now imagine you continuously map and unmap a single page in
increments of 2MiB. Consider the following mapping pattern:
1. map at 0x00000000 and then unmap at 0x00000000
2. map at 0x00200000 and then unmap at 0x00200000
3. map at 0x00400000 and then unmap at 0x00400000
4. So on until IOVA is exhausted...

<img
  src="/pgtable/iommu_iova_sweep_small.gif"
  alt="Mapping size comparison"
  style="
    display: block;
    width: min(1300px, calc(100vw - 2rem));
    max-width: none;
    height: auto;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  "
/>

With a 512 GiB IOVA address space, you can make 262144 map calls to fully
exhaust the address space and maximize the number of empty page table with this
page table and address space configuration. The final results show 262,144
empty page tables occupying 1 GiB of memory. If you **really** wanted to
maximize the number of empty page tables, you would need a 4KiB * 512^4 = 256
TiB IOVA address space resulting in 134,217,726 empty page tables, a whopping
512 GiB of page table overhead.

This is of course, a contrived example. No driver is going to happenstance map
a page every 2MiB interval hundreds of thousands of times. So the real question
is, how bad can it get under real life workloads.

Let's run a little experiment. The IOMMU API signature looks something like
this:
```C
int iommu_map(struct iommu_domain *domain,
              unsigned long iova,
              phys_addr_t paddr,
              size_t size,
              int prot,
              gfp_t gfp);
```
The important arguments for our purposes are `iova`, `paddr`, and `size`.
`iova` is the virtual address being mapped to the physical page frames starting
from `paddr`. `size` is the size of the mapping. The IOMMU API requires page
aligned arguments meaning `iova`, `paddr`, and `size` must be page aligned
(multiples of the page size).

### Impact of mapping size
Let's first try varying `size` and study how that impacts our page table state.
One simulation that I ran was mapping 64MiB in increasingly large map call
sizes so for example, map with 4KiB, then 8KiB, then 12KiB, and so on until
4MiB. This effectively exhausts all the options on a 4KiB page system with max
order of 10 for the buddy allocator.

<img
  src="/pgtable/size_sweep_comparison.png"
  alt="Mapping size comparison"
  style="
    display: block;
    width: min(1300px, calc(100vw - 2rem));
    max-width: none;
    height: auto;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  "
/>

As expected, the number of `iommu_map` calls decreases with the map call size.
This is simply a function of 64MiB / map size, rounded up, which explains the
curve. What's more interesting are the cliffs at the 2MiB and 4MiB mapping size
marks. In these cases, the IOVA and physical addresses align for 2MiB block
mappings, so no L3 page tables need to be allocated. We only need 32 leaf
mappings to cover 64MiB instead of 16,384 individual 4KiB mappings. The L0, L1,
and L2 tables remain allocated, leaving one empty L2 table after unmapping.

Another interesting pattern is the gradual decrease in the number of empty from
2MiB toward 4MiB. This is because if a single unmap covers a 2MiB aligned
range, the table can be freed. However, if the range is split between two unmap
calls (ie unaligned), each call only removes part of the table's mappings and
the empty table remains allocated. As the call size increases, we need fewer
calls to unmap the same 64MiB. This means fewer  calls that split a table's
range, allowing more tables to be freed. Peak page table memory mostly stays
the same through this part of the graph. What changes is how much of that
memory remains allocated after unmapping.

The sharper dips along this slope happen when call boundaries repeatedly line
up with 2MiB table boundaries. For example, with 3MiB calls, every second
boundary  a multiple of 2MiB. This alignment allows more tables to fit entirely
within individual unmap calls. In this run, all 32 L3 tables are allocated, but
21 are freed during unmapping, leaving 11 empty L3 tables. Increasing the call
size by just 4KiB breaks that pattern and leaves 21 empty L3 tables instead.
This is different from the dips at exactly 2MiB and 4MiB, where the L3 tables
were never allocated in the first place.

You might also wonder why the number of leaf mappings barely changes for most
call sizes. Shouldn't a 3MiB call use one 2MiB block mapping and then 4KiB
mappings for the remaining 1MiB? It can, but the IOVA and physical address must
reach a 2MiB boundary together. In this simulation, physical addresses increase
from zero while the IOVA allocator assigns addresses downward from 64GiB. The
first 3MiB call starts at physical address zero and IOVA 64GiB minus 3MiB. The
physical address is 2MiB aligned, but the IOVA is offset by 1MiB. Advancing 1MiB
aligns the IOVA but misaligns the physical address, so they never line up for a
block mapping. This mismatch also occurs in the subsequent full-sized 3MiB
calls, so the workload still uses 16,384 individual 4KiB leaves. These counts
depend on the addresses chosen by this allocator. An allocator that considers
physical alignment when choosing IOVAs could allow more block mappings.

### Impact of Alignment
Okay, so you might be thinking, "simple, I'll just round up to 2MiB whenever
possible". Remember that a block mapping also requires alignment of the IOVA
and physical address. A 2MiB unmap also needs an aligned IOVA to cover an entire
L3 table. Choosing a larger mapping size only gets us part of the way there.

For this experiment, I kept the total at 64MiB and used 32 map calls of 2MiB
each, with all physical addresses 2MiB aligned. I then varied how many calls
also received a 2MiB-aligned IOVA. The remaining calls received an IOVA offset
by just 4KiB. Each call gets a fixed 4MiB IOVA slot so that mappings do not
share L3 tables. This reserves 128MiB of IOVA space in every run, but only
64MiB is actually mapped.

<img
  src="/pgtable/iommu_alignment_comparison.png"
  alt="IOVA alignment comparison"
  style="
    display: block;
    width: min(1300px, calc(100vw - 2rem));
    max-width: none;
    height: auto;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  "
/>

Observe the experiment results above. The number of map and unmap calls stays
at 32 throughout the experiment, but the page table footprint changes
dramatically. An aligned call uses one 2MiB leaf mapping. A misaligned call
needs 512 individual 4KiB leaves, spread across two L3 tables because the range
crosses a 2MiB boundary. Every additional aligned call avoids allocating those
two tables, saving 8KiB. This explains the straight decrease in page table
memory. With no aligned calls, we allocate 67 tables occupying 268KiB. With
all calls aligned, we only need the L0, L1, and L2 tables, occupying 12KiB.

The leaf mapping counts follow the same pattern. As more calls become aligned,
the number of 4KiB leaves decreases from 16,384 to zero, while the number of
2MiB leaves increases from zero to 32.

Notice that peak and final page table memory overlap. Each misaligned 2MiB
unmap removes part of two L3 tables, leaving both allocated and empty. The
aligned mappings avoid creating those tables in the first place. At 100%
alignment, one empty L2 table still remains after unmapping. So even with the
same mapping size, physical backing, and number of API calls, shifting the
IOVA by just 4KiB can leave a lasting difference in memory usage.

What this experiment shows is that the addresses chosen for mappings can matter
just as much as their sizes. An IOVA allocator that considers physical
alignment has an opportunity to avoid allocating page tables that would
otherwise remain long after the mappings are gone. It also isn't too difficult
to force 2MiB alignment. An IOVA is per domain and most clients don't map
insanely large amounts of memory so the address space is sparse enough to force
every IVOA to be 2MiB aligned.

However, the same can't be said for the physical addrss. Remember that the
physical address also has to be aligned. The problem with this is that physical
pages are shared with the entire machine and 2MiB aligned pages can be scarce,
especially during memory pressure where there is high fragmentation. You can
check this youself using the `stress-ng` tool and `/proc/buddyinfo`. I ran the
following command to introduce aritificial memory pressure.

```bash
stress-ng --vm 1 \
  --vm-bytes 128G \
  --vm-keep \
  --vm-populate \
  --vm-madvise nohugepage \
  --timeout 5m \
  --metrics-briefk
```

<img
  src="/pgtable/node0_large_block_capacity.png"
  alt="IOVA alignment comparison"
  style="
    display: block;
    width: min(1300px, calc(100vw - 2rem));
    max-width: none;
    height: auto;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  "
/>

You can see that the availability of 2MiB or higher allocations decrease very
rapidly.

## So what's the point?
So what am I trying to get at? I had a hard time trying to put a word to what I
was seeing with these experiments. I think the best way to describe all of
these shortcomings is that the IOMMU and possible the MM abstractions are
leaky. A "leaky abstraction" is a poor attempt to hide the complexity of an
abstraction but end up requiring the user to understand these complexities.

That being said, I do believe that these address translation (map, unmap)
abstraction is a fairly good abstraction. The fact that I had to write an
entire simulation to try to illustrate its shortcomings is proof of that. The
problems that I identify in this experiment are not representative of 99% of
IOMMU usage. That being said, with higher density mappings and larger memory
mappings, this resource overhead of address translation is becoming real
problem. And it's also not just me who thinks that. There are [efforts in
upstream
Linux](https://lore-kernel.gnuweeb.org/linux-iommu/20261109145250.GO663069@ziepe.ca/T/)
to address this issue.
