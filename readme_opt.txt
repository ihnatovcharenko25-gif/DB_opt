Комплексний запит збільшив час планування, але загалом нова query швидша в 10 разів
Композитний індекс працює десь в три рази швидше за три окремі, бо зменшує кількість читань з диска:
Buffers: shared hit=1 read=1494
Index Only Scan using idx_opt_orders_composite on opt_orders o  (cost=0.42..42288.43 rows=436940 width=24) (actual time=43.333..43.431 rows=505.00 loops=1)
замість початкового
Buffers: shared hit=7353
Parallel Seq Scan on opt_orders o1  (cost=0.00..16728.00 rows=60686 width=24) (actual time=0.013..79.232 rows=165814.33 loops=3)

Сортування (одна з найважчих операцій, дала найбільший приріст швидкості):
Incremental Sort  (cost=54.37..97786.70 rows=43873 width=24) (actual time=45.519..45.521 rows=15.00 loops=1)
        Sort Key: o.order_date, opt_products.product_name
        Presorted Key: o.order_date
        Full-sort Groups: 1  Sort Method: top-N heapsort  Average Memory: 26kB  Peak Memory: 26kB
        Buffers: shared hit=1869 read=1494
замість 
Sort  (cost=40601.34..40661.79 rows=24182 width=24) (actual time=444.724..444.729 rows=13.00 loops=3)
              Sort Key: "*SELECT* 2".order_date, p.product_name
              Sort Method: top-N heapsort  Memory: 26kB
              Buffers: shared hit=19406 read=267

-----------------------------------------------------------------------------
UNOPTIMIZED 
Limit  (cost=41601.36..41603.11 rows=15 width=24) (actual time=491.008..501.653 rows=15.00 loops=1)
  Buffers: shared hit=19406 read=267
  ->  Gather Merge  (cost=41601.36..48360.72 rows=58037 width=24) (actual time=491.007..501.650 rows=15.00 loops=1)
        Workers Planned: 2
        Workers Launched: 2
        Buffers: shared hit=19406 read=267
        ->  Sort  (cost=40601.34..40661.79 rows=24182 width=24) (actual time=444.724..444.729 rows=13.00 loops=3)
              Sort Key: "*SELECT* 2".order_date, p.product_name
              Sort Method: top-N heapsort  Memory: 26kB
              Buffers: shared hit=19406 read=267
              Worker 0:  Sort Method: top-N heapsort  Memory: 26kB
              Worker 1:  Sort Method: top-N heapsort  Memory: 26kB
              ->  Hash Join  (cost=4248.88..40008.04 rows=24182 width=24) (actual time=40.166..424.995 rows=106273.67 loops=3)
                    Hash Cond: ("*SELECT* 2".product_id = p.product_id)
                    Join Filter: ((("*SELECT* 2".order_date >= '2023-01-01'::date) AND ("*SELECT* 2".order_date <= '2024-01-01'::date)) OR (("*SELECT* 2".order_date >= '2025-01-01'::date) AND ((p.product_category)::text <> ALL ('{Category2,Category1,Category3,Category4}'::text[]))))
                    Rows Removed by Join Filter: 158489
                    Buffers: shared hit=19374 read=267
                    ->  Parallel Append  (cost=3771.88..39229.61 rows=114822 width=8) (actual time=36.501..320.709 rows=264762.33 loops=3)
                          Buffers: shared hit=18612 read=267
                          ->  Subquery Scan on "*SELECT* 2"  (cost=6715.66..17230.08 rows=54136 width=8) (actual time=59.761..252.794 rows=296844.00 loops=1)
                                Buffers: shared hit=9261 read=267
                                ->  Parallel Hash Join  (cost=6715.66..16688.72 rows=54136 width=66) (actual time=59.759..233.150 rows=296844.00 loops=1)
                                      Hash Cond: (o2.client_id = c2.id)
                                      Buffers: shared hit=9261 read=267
                                      ->  Parallel Bitmap Heap Scan on opt_orders o2  (cost=3339.06..13170.01 rows=54136 width=24) (actual time=16.016..67.192 rows=296844.00 loops=1)
                                            Recheck Cond: (order_date > '2025-01-01'::date)
                                            Buffers: shared hit=7355 read=267
                                            Worker 1:  Heap Blocks: exact=7353
                                            ->  Bitmap Index Scan on idx_opt_orders_date  (cost=0.00..3306.58 rows=297354 width=0) (actual time=14.332..14.333 rows=296844.00 loops=1)
                                                  Index Cond: (order_date > '2025-01-01'::date)
                                                  Index Searches: 1
                                                  Buffers: shared hit=2 read=267
                                      ->  Parallel Hash  (cost=2641.29..2641.29 rows=58824 width=16) (actual time=43.219..43.219 rows=100000.00 loops=1)
                                            Buckets: 131072  Batches: 1  Memory Usage: 5728kB
                                            Buffers: shared hit=1906
                                            ->  Parallel Seq Scan on opt_clients c2  (cost=0.00..2641.29 rows=58824 width=16) (actual time=0.012..21.441 rows=100000.00 loops=1)
                                                  Filter: ((status)::text <> 'ACTIVE'::text)
                                                  Buffers: shared hit=1906
                          ->  Subquery Scan on "*SELECT* 1"  (cost=3771.88..21425.42 rows=60686 width=8) (actual time=17.241..221.948 rows=165814.33 loops=3)
                                Buffers: shared hit=9351
                                ->  Hash Join  (cost=3771.88..20818.56 rows=60686 width=66) (actual time=17.240..209.447 rows=165814.33 loops=3)
                                      Hash Cond: (o1.product_id = p1.product_id)
                                      Buffers: shared hit=9351
                                      ->  Parallel Hash Join  (cost=3376.59..20263.91 rows=60686 width=8) (actual time=14.949..166.274 rows=165814.33 loops=3)
                                            Hash Cond: (o1.client_id = c1.id)
                                            Buffers: shared hit=9259
                                            ->  Parallel Seq Scan on opt_orders o1  (cost=0.00..16728.00 rows=60686 width=24) (actual time=0.013..79.232 rows=165814.33 loops=3)
                                                  Filter: ((EXTRACT(year FROM order_date) >= '2023'::numeric) AND (((order_date >= '2023-01-01'::date) AND (order_date <= '2024-01-01'::date)) OR (order_date >= '2025-01-01'::date)))
                                                  Rows Removed by Filter: 167519
                                                  Buffers: shared hit=7353
                                            ->  Parallel Hash  (cost=2641.29..2641.29 rows=58824 width=16) (actual time=14.668..14.669 rows=33333.33 loops=3)
                                                  Buckets: 131072  Batches: 1  Memory Usage: 5728kB
                                                  Buffers: shared hit=1906
                                                  ->  Parallel Seq Scan on opt_clients c1  (cost=0.00..2641.29 rows=58824 width=16) (actual time=0.021..16.521 rows=100000.00 loops=1)
                                                        Filter: ((status)::text <> 'ACTIVE'::text)
                                                        Buffers: shared hit=1906
                                      ->  Hash  (cost=270.29..270.29 rows=10000 width=4) (actual time=2.227..2.227 rows=10000.00 loops=3)
                                            Buckets: 16384  Batches: 1  Memory Usage: 480kB
                                            Buffers: shared hit=92
                                            ->  Index Only Scan using opt_products_pkey on opt_products p1  (cost=0.29..270.29 rows=10000 width=4) (actual time=0.101..0.973 rows=10000.00 loops=3)
                                                  Heap Fetches: 0
                                                  Index Searches: 3
                                                  Buffers: shared hit=92
                    ->  Hash  (cost=352.00..352.00 rows=10000 width=20) (actual time=3.569..3.569 rows=10000.00 loops=3)
                          Buckets: 16384  Batches: 1  Memory Usage: 642kB
                          Buffers: shared hit=756
                          ->  Seq Scan on opt_products p  (cost=0.00..352.00 rows=10000 width=20) (actual time=0.357..1.898 rows=10000.00 loops=3)
                                Buffers: shared hit=756
Planning:
  Buffers: shared hit=40
Planning Time: 1.884 ms
Execution Time: 501.886 ms



-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------


OPTIMIZED

Limit  (cost=54.37..87.78 rows=15 width=24) (actual time=45.520..45.523 rows=15.00 loops=1)
  Buffers: shared hit=1869 read=1494
  ->  Incremental Sort  (cost=54.37..97786.70 rows=43873 width=24) (actual time=45.519..45.521 rows=15.00 loops=1)
        Sort Key: o.order_date, opt_products.product_name
        Presorted Key: o.order_date
        Full-sort Groups: 1  Sort Method: top-N heapsort  Average Memory: 26kB  Peak Memory: 26kB
        Buffers: shared hit=1869 read=1494
        ->  Nested Loop  (cost=1.14..96195.64 rows=43873 width=24) (actual time=43.627..45.422 rows=60.00 loops=1)
              Buffers: shared hit=1869 read=1494
              ->  Nested Loop  (cost=0.72..56276.59 rows=86820 width=40) (actual time=43.615..44.971 rows=98.00 loops=1)
                    Buffers: shared hit=1477 read=1494
                    ->  Index Only Scan using idx_opt_orders_composite on opt_orders o  (cost=0.42..42288.43 rows=436940 width=24) (actual time=43.333..43.431 rows=505.00 loops=1)
                          Filter: (((order_date >= '2023-01-01'::date) AND (order_date <= '2024-01-01'::date)) OR (order_date >= '2025-01-01'::date))
                          Rows Removed by Filter: 302324
                          Heap Fetches: 0
                          Index Searches: 1
                          Buffers: shared hit=1 read=1494
                    ->  Memoize  (cost=0.30..0.32 rows=1 width=20) (actual time=0.003..0.003 rows=0.19 loops=505)
                          Cache Key: o.product_id
                          Cache Mode: logical
                          Hits: 13  Misses: 492  Evictions: 0  Overflows: 0  Memory Usage: 38kB
                          Buffers: shared hit=1476
                          ->  Index Scan using opt_products_pkey on opt_products  (cost=0.29..0.31 rows=1 width=20) (actual time=0.002..0.002 rows=0.19 loops=492)
                                Index Cond: (product_id = o.product_id)
                                Filter: ((product_category)::text = 'Category5'::text)
                                Rows Removed by Filter: 1
                                Index Searches: 492
                                Buffers: shared hit=1476
              ->  Index Scan using opt_clients_pkey on opt_clients  (cost=0.42..0.46 rows=1 width=16) (actual time=0.004..0.004 rows=0.61 loops=98)
                    Index Cond: (id = o.client_id)
                    Filter: ((status)::text = 'inactive'::text)
                    Rows Removed by Filter: 0
                    Index Searches: 98
                    Buffers: shared hit=392
Planning:
  Buffers: shared hit=58 read=1
Planning Time: 36.240 ms
Execution Time: 45.641 ms