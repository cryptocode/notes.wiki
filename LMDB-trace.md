The `lmdb-trace` branch injects tracing code into a custom `mdb.c` source file, enabling I/O stats to be collected while running the node, including call stacks to help identify call sites of heavy I/O operations.

## Build
Check out the branch, run cmake and build. A clean may be needed before the build.

_Depending on OS, you might want to adjust the start/count positions of backtraces (there are 3 instances of boost::stacktrace::stacktrace in the code) - currently only tested on macOS_

## Environment variables

The following variables controls the tracer:

### Output frequency
`LMDB_TRACE_FREQ=N` sets the number of seconds between each stat dump to `stdout`

### Transaction tracing
`LMDB_TRACE_TX=ON` will output bytes written and read during the transaction. The number of transactions displayed is controlled by `LMDB_TRACE_TX_COUNT=N` (default 10), and is sorted descending by bytes read+written.

If `LMDB_TRACE_TX_COLLATE=ON` is set, only the most expensive thread of each unique stack trace is dumped. Without this flag, the output will be dominated by multiple threads doing the same thing (such as batch block processing).

Instead of LMDB_TRACE_TX=ON, `LMDB_TRACE_TX_DYNAMIC=N` can be set, which will clear the transaction stats every N seconds.

### Table tracing
`LMDB_TRACE_DBI=ON` will output I/O stats for each LMDB table.

### Flush tracing
`LMDB_TRACE_PAGEFLUSHES=ON` will output the number of pages flushed to disk since the process started.

## Example

The following example outputs all stat types every 3 seconds:

```
LMDB_TRACE_FREQ=3 LMDB_TRACE_TX_COLLATE=ON \
LMDB_TRACE_TX_COUNT=6 LMDB_TRACE_TX=ON LMDB_TRACE_DBI=ON \
LMDB_TRACE_PAGEFLUSHES=ON \
nano_wallet --data_path TESTSYNC3
```

Sample output after running for less than a miunte on the beta network:

```
LMDB I/O trace 22:24:44
               :     1K r (  8 KB),     2K w (  8 MB),      0 d (   0 b)
           main:     14 r (  1 KB),     17 w ( 949 b),      0 d (   0 b)
 82809959353DC7:     7K r (240 KB),      0 w (   0 b),      0 d (   0 b)
    accounts_v1:    56K r (  7 MB),      0 w (   0 b),      0 d (   0 b)
           send:    47K r (  1 MB),      0 w (   0 b),      0 d (   0 b)
        receive:    47K r (  1 MB),      0 w (   0 b),      0 d (   0 b)
           open:    47K r (  1 MB),      0 w (   0 b),      0 d (   0 b)
         change:    47K r (  1 MB),      0 w (   0 b),      0 d (   0 b)
          state:   214K r (  6 MB),      0 w (   0 b),      0 d (   0 b)
       state_v1:   214K r (  6 MB),      0 w (   0 b),      0 d (   0 b)
        pending:     42 r (  4 KB),      0 w (   0 b),      0 d (   0 b)
     pending_v1:     52 r (  5 KB),      0 w (   0 b),      0 d (   0 b)
 representation:     73 r (  3 KB),      0 w (   0 b),      0 d (   0 b)
      unchecked:      0 r (   0 b),   110K w ( 33 MB),      0 d (   0 b)
           vote:     28 r (  4 KB),     66 w ( 10 KB),      0 d (   0 b)
  online_weight:     41 r ( 984 b),      0 w (   0 b),      0 d (   0 b)
           meta:      4 r ( 256 b),      0 w (   0 b),      0 d (   0 b)
          peers:     33 r ( 594 b),      0 w (   0 b),      0 d (   0 b)

Heaviest transactions since start (collated):
  tx#1978: 173696 r (7 MB), 42029 w (12 MB), 0 d (0 b), 215725 tot ( 20 MB)
    5.43s - mdb_store::tx_begin <= mdb_store::tx_begin_write <= block_processor::process_batch <= block_processor::process_blocks <=

  tx#0: 1065 r (8 KB), 2126 w (8 MB), 0 d (0 b), 3191 tot (  8 MB)
    1.47s - mdb_store::tx_begin <= mdb_store::tx_begin_write <= mdb_store::mdb_store <= mdb_store::mdb_store <=

  tx#1958: 65532 r (2 MB), 0 w (0 b), 0 d (0 b), 65532 tot (  2 MB)
    2.47s - mdb_store::tx_begin <= mdb_store::tx_begin_read <= block_processor::process_batch <= block_processor::process_blocks <=

  tx#141: 130 r (20 KB), 0 w (0 b), 0 d (0 b), 130 tot ( 20 KB)
    0.01s - mdb_store::tx_begin <= mdb_store::tx_begin_read <= frontier_req_client::frontier_req_client <= frontier_req_client::frontier_req_client <=

  tx#1984: 1 r (8 b), 19 w (12 KB), 0 d (0 b), 20 tot ( 12 KB)
    0.00s - mdb_store::tx_begin <= mdb_store::tx_begin_write <= node::ongoing_store_flush <= node::ongoing_store_flush::$_38::operator const <=

  tx#25: 35 r (3 KB), 0 w (0 b), 0 d (0 b), 35 tot (  3 KB)
    0.03s - mdb_store::tx_begin <= mdb_store::tx_begin_read <= t::accounts::refresh_wallet_balance <= t::accounts::accounts <=

Total page flushes per backtrace:
  6dfaf99ad3: 1142 pages (4 MB): mdb_store::mdb_store <= mdb_store::mdb_store <=
  6dfe4a47f5: 22 pages (88 KB): node::ongoing_store_flush <= node::ongoing_store_flush::$_38::operator const <=
  6dffbd2056: 11838 pages (46 MB): block_processor::process_batch <= block_processor::process_blocks <=
```
