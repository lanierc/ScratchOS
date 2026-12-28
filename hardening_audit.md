# ScratchOS hardening notes

These notes record concerns from an earlier review. They are a review checklist, not a verified assessment of the current tree. Recheck each item against the implementation before treating it as an open defect or marking it resolved.

## Correctness and concurrency

- **Heap and disk access:** Review synchronization around `kmalloc`, `kfree`, `lafs_write`, and `lafs_read`. Concurrent operations must not corrupt heap metadata or interleave ATA requests.
- **VFS node ownership:** Check allocations in `lafs_vfs_finddir`. Every allocated `vfs_node_t` needs a defined owner and lifetime to avoid leaks during repeated directory lookups.
- **Directory entry storage:** Review the shared `static struct vfs_dirent dirent` in `lafs.c`. A second caller must not overwrite results still in use by the first.
- **Task list updates:** Check whether `create_task` protects changes to `task_list` from scheduler interrupts.

## Performance

- **Metadata writes:** Review `save_metadata`. Writing the full inode table for each change may be unnecessary; track modified sectors where practical.
- **Frame allocation:** Check whether `alloc_frame` restarts its bitmap search at the beginning on every allocation. A search hint could reduce repeated scans.
- **Disk caching:** Consider a block cache for repeated reads. Measure the workload before choosing cache size or claiming a speedup.
- **TLB invalidation:** Review invalidation in `paging_map_memory`. Single-page changes may use `invlpg`; broader mapping changes need an appropriate invalidation strategy.

## Memory management

- **Heap capacity:** Review the fixed heap size and how allocation failure is handled. A growing heap would need coordination with paging and physical memory allocation.
- **Allocation failures:** Audit callers of `kmalloc` for missing null checks and incomplete cleanup on failure.
- **Memory routines:** Profile `memcpy` and `memset` before replacing byte-wise implementations. Wider operations need correct alignment and tail handling.

Start with concurrency, ownership, and allocation failure handling. Performance changes should follow measurements and preserve correctness.
