# Welcome to the WeBareBears_uArch wiki!  
_`Below are possible advance design options followed by their explanations:`_  
• **Cache organization design Options**  
– 4-way set-associative or higher L2 cache with LRU Policy (Pseudo or True)  
– Greater than 3 cycle multi-cycle L2 cache hit  
• **Advanced cache options**  
– Victim cache  
– Non-blocking L1 cache  
– Banked L1/L2 cache  
• **Branch prediction options**  
– Local branch history table  
– Global 2-level branch history table  
– Tournament Branch Predictor  
– Branch target buffer, support for unconditional + indirect branches  
– 4-way set-associative or higher BTB  
• **Prefetch design options**  
– Software prefetching  
– Hardware prefetching (Basic)  
– Hardware prefetching (Advanced)  
• **Difficult design options**  
– Memory stage leapfrogging  
– Early branch resolution in EX stage  
• **Superscalar design options**  
– Multiple Issue  
– Register Renaming  
– Scoreboarding  
– Tomasulo  

### Cache organization design Options
– **Multi-cycle L2 cache**
Depending on the size of your L2 cache, you may find that you can achieve a higher
clock frequency by designing your L2 cache to take several cycles to complete L1 cache requests. This design
option requires you to make modifications to your L2 cache controller and to constrain your design properly
for timing analysis. It is possible to tell the Timing Analyzer to allow 2 cycles to complete the corresponding
register-register transfer. To set up a multicycle path , followthis tutorial: https://www.altera.com/support/supportresources/
design- examples/design-software/timequest/tq-multicycle-path.html To understand howto modify
your cache control logic, this forumentrywould be useful : http://www.alteraforum.com/forum/showthread.php?t=5576  

### Advanced cache options
– **Victim cache**
This is a version of the eviction write buffer on steroids. The buffer is expanded to be fully associative
with multiple entries (typically 8-16), is filled with data even on clean evictions, and is not necessarily
written back to DRAM immediately. This enables a direct-mapped cache to appear to have higher
associativity by using the victim buffer only when conflict misses occur. This is only recommended for
groups who love cache.  
– **Non-blocking L1 cache** 
While a blocking cache services a miss, no other cache accesses can be serviced,
even if there is a hit. A non-blocking cache instead has the ability to queue misses in MSHRs
(miss status holding registers) while continuing to service hits. In order for this ability to be useful, the
processor must be able to support either out-of-order execution or memory-stage leapfrogging.  
– **Banked L1/L2 cache** 
A banked cache further divides each cache way into banks, which hold separate
chunks of addresses. Each bank can be accessed in parallel, so that multiple memory accesses can
begin service at once if there is no ’bank conflict’; that is, each request is directed to a different bank.
This option is useful for L1 for groups with a multiple issue processor, and for L2 in the case of having
both an i-cache and d-cache miss.  

### Branch prediction options 
– **Branch target buffer**
This component stores the destination of recent branch instructions so that when they are fetched
again, the IF stage can immediately fetch their target if the branch is predicted taken. For unconditional
branches that are always taken, you can store information to ensure that those instructions
always jump. For these other control instructions, the destination can change depending on a register
or memory value. However, you can still store a destination and later check to see if this address has
changed.  
– **Local branch history table**
This is conceptually the simplest dynamic branch prediction scheme that earns points. It contains a
table of 2-bit predictors indexed by a a combination of the PC values and the history of conditional
branches at those PC values.  
– **Global 2-level branch history table**
A global branch history register records the outcomes of the last N branches, which it then combines
with (some bits of) the PC to forma history table index. From there it works the same as the local BHT.
By recording the past few branches, this scheme is able to to take advantage of correlations between
branches in order to boost the prediction rate.  
– **Tournament branch predictor**
A tournament branch predictor chooses between two different branch prediction schemes based on
which is more likely to be correct. Youmustmaintain two different branch predictors (e.g. both a local
and a global predictor) and then add the tournament predictor to select between which of the two is
the best predictor to use for a branch. This predictor should use the two bit counter method to make
its selection, and should update on a per-branch basis.  

### Prefetch design options 
_Prefetching operation is a technique that helps us avoid cache misses. Rather than_
_waiting for a cache miss to perform a memory fetch, prefetching anticipates such misses and issues a fetch_
_to the memory system in advance of the actual memory reference. This prefetch proceeds in parallel with_
_normal instructions execution, allowing the memory system time to transfer the desired data to cache._
_Here are several options of implementing prefetching._  
– **Software prefetching** 
Implement a prefetching instruction that fetches the line of data from memory
that contains the byte specified with the source operand. When this prefetch instruction is executed,
the address calculated from the source operand is sent tomemory without forcing the processor to wait
for a response. Exp: PREFETCH R1, OFFSET ; cache <- line(mem[R1 + OFFSET]) Implement a compiler
to compile the assembly code to machine code (youmay exploit the unsed RTI instruction). Profile the
test code and insert the prefetch instruction to where it improves performance best. Extra points will
be awarded if you implement a program analyzer that automatically insert prefetch instruction to test
code and deliver performance improvement.  
– **Hardware prefetching (Basic)** 
One block lookahead (OBL) prefetch, one of the sequential prefetching
scheme that takes advantage of spatial locality and is easy to implement. This approach initiates a
prefetch for line i + 1 whenever line i is accessed and results in a cache miss. If i + 1 is already cached,
no memory access is initiated.  
– **Hardware prefetching (Advanced)** 
PC based strided prefetching. This prefetching scheme is based on
following idea: *Record the distance between the memory addresses referenced by a load instruction
(i.e. stride of the load) as well as the last address referenced by the load. *Next time the same load
instruction is fetched, prefetch last address + stride. For more detail, refer to Baer and Chen, â˘AIJAn
effective on-chip preloading scheme to reduce data access penalty,â˘A˙ISC 1991.  

### Difficult design options
– **Memory stage leapfrogging**
This allows independent instructions to “jump past” the memory stage if/when there is a data cache
miss. Beware! This requires extra special care to make sure that the register file values and condition
codes are set correctly when the stalled instruction finally completes.  
– **Early branch resolution in EX stage**  
Sometimes branches can be resolved early, sometimes they can’t. If your design can resolve branches
early when they can, you get points. Beware! This is very tricky to get right, and correctness depends
on how your pipeline is laid out. In other words, nobody can help you on this, since your design will
surely be different than any other design. It is also possible to do branch resolution even earlier, and
would be worth more points, but we do not recommend trying it, since it is very tricky.  

### Superscalar design options
– **Multiple Issue**
A multiple issue processor is capable of dispatching and committing multiple instructions in a single
cycle. This requires modifications to several major structures in your pipeline. First, you must be capable
of fetching multiple instructions from your icache in a single cycle. You also must expand your
register file ports to accommodate operand fetching and simultaneous writes. Your forwarding and
hazard detection logic will need to detect dependencies between in-flight instructions in the same as
well as different pipeline stages. In order to see the most performance improvement for this option,
implement in conjunction with banked caches.  
– **Scoreboarding, Tomasulo**
These options are for designs that support parallel execution of multiple instructions and cannot be
combined with bonus points for memory stage leapfrogging. In general, we do not recommend these
options for any groups, but some groups insist on doing them, and some even succeed. For documentation,
see the textbook.  
For full scoreboarding points, you may implement an out-of-order processor based on the scoreboarding
structure discussed in class. This option requires that you also implement register renaming. Discuss
with yourmentor TA for more details.  
– **Register Renaming** Just like forwarding is used to fix read after write hazards in your pipeline, register
renaming can fix write after write dependencies. WAWdependencies are not an issue in standardMP3
pipelines, but can arise if you implement memory stage leapfrogging or multiple issue, which means
you may only get points for register renaming if you implement one of these two features. For scoreboarding
and Tomasulo, register renaming is required and the points for register renaming are included
in the points for those options.  