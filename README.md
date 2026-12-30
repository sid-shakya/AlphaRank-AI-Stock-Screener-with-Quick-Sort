# AlphaRank-AI-Stock-Screener-with-Quick-Sort

## Objective
This project builds AlphaRank, a Python stock screener that sorts stocks by an AI buy score so an investor can see the best picks first. The stocks and scores are generated fake data, so the program needs no real market data or account. Sorting the list is the step that turns many scores into one ranked list an investor can read quickly. The project also tests how fast two versions of Quick Sort run as the list grows to 50,000 stocks.

## Skills Learned
- Making a Stock class whose comparison rules sort the best buy score first
- Writing a partition step that uses the first item as the pivot and returns its final position
- Writing a recursive Quick Sort that stops on pieces with one item or none
- Improving Quick Sort with median-of-three pivots and insertion sort for small pieces
- Timing sorts over 41 trials per size and checking each result for correct order
- Using N log N and N² growth rates and R² values to judge measured times

## Tools Used
- Python, used for all program files and the tests
- IDLE, used to run the demo, the screening, and the growth tests
- Excel, used to graph the mean sort times and add the trendlines
- Claude and ChatGPT, used as disclosed in the assignment

## Steps

### Part 1: Program Requirements and Relevance
The screener ranks 5,000 fake stocks by a buy score from 0 to 100. Each stock has a four-letter ticker, one of eight sectors, a price from $5 to $500, and a score with two decimals. The score is built from three made-up signals: momentum, news sentiment, and valuation. The program shows the top 10 picks, the number of repeated scores, the sort time, and a check that the list is in order. The data is a simulation, so the program is not meant to give real investment advice.

### Part 2: Choosing Quick Sort
Quick Sort sorts inside the same list, so it does not need a second list of 50,000 stocks. Its average time is O(N log N), and I had already built and tested it in earlier assignments. The stock class defines its own comparison rules, so Quick Sort works on stocks without any changes. For the largest lists, I also used the OptimizedQuickSort version.

### Part 3: Building the Stock Data
StockGenerator makes each buy score by adding three random signals from 0 to 100, weighted 0.40, 0.35, and 0.25, then rounding to two decimals. Rounding makes some stocks share a score, which is one of the special situations the project tests.

![Ref 1: Source code for the Stock comparison rules, where __lt__ returns true when a stock's buy score is higher.](images/ref1.png)
*Ref 1: Source code for the Stock comparison rules, where __lt__ returns true when a stock's buy score is higher.*

![Ref 2: Source code for StockGenerator.makeBuyScore, which mixes three random signals with weights and rounds the result to two decimals.](images/ref2.png)
*Ref 2: Source code for StockGenerator.makeBuyScore, which mixes three random signals with weights and rounds the result to two decimals.*

### Part 4: Partition and Quick Sort
The partition method uses the first stock in the piece as the pivot. It moves each stock that ranks at least as high as the pivot to the left side, places the pivot between the two sides, and returns the pivot's final position. The recursive Quick Sort method sorts the left and right sides, and it stops when a piece has one stock or none.

![Ref 3: Source code for the partition method, which uses the first item as the pivot and returns the pivot's final position.](images/ref3.png)
*Ref 3: Source code for the partition method, which uses the first item as the pivot and returns the pivot's final position.*

![Ref 4: Source code for the recursive QuickSort._sortRange method, which stops on pieces with one item or none.](images/ref4.png)
*Ref 4: Source code for the recursive QuickSort._sortRange method, which stops on pieces with one item or none.*

### Part 5: Optimized Quick Sort
The optimized version finishes pieces of 10 stocks or fewer with insertion sort. For larger pieces, it uses partition3, which picks the median of the first, middle, and last stocks as the pivot. This avoids the slow case that happens when the first stock is a poor pivot.

![Ref 5: Source code for the OptimizedQuickSort._sortRange method, which uses insertion sort on small pieces and a median-of-three pivot on larger ones.](images/ref5.png)
*Ref 5: Source code for the OptimizedQuickSort._sortRange method, which uses insertion sort on small pieces and a median-of-three pivot on larger ones.*

### Part 6: Timing Experiment
The timing method makes a new random list before starting the stopwatch, so only the sorting is timed. It also checks that the stocks are ranked after every run. If they are not, the program raises an error, so a bug cannot produce a fast but wrong time.

![Ref 6: Source code for computeTimeAnalysis, which builds a new list for each run, times only the sort, and checks the ranking after each run.](images/ref6.png)
*Ref 6: Source code for computeTimeAnalysis, which builds a new list for each run, times only the sort, and checks the ranking after each run.*

### Part 7: Testing
Nine unit tests covered the stock comparison rules, the generator, repeated scores, and both sorts. All nine passed.

![Ref 7: IDLE Shell output showing all nine StockScreenerTest tests passing.](images/ref7.png)
*Ref 7: IDLE Shell output showing all nine StockScreenerTest tests passing.*

### Part 8: Small Demo
The demo sorted 12 stocks with each sort. Both outputs list the best buy score first, and both runs printed True for the ranking check. The best pick was QXPV with a score of 81.51.

![Ref 8: IDLE Shell output of the small demo with QuickSort, showing 12 stocks before and after sorting and True for the ranking check.](images/ref8.png)
*Ref 8: IDLE Shell output of the small demo with QuickSort, showing 12 stocks before and after sorting and True for the ranking check.*

![Ref 9: IDLE Shell output of the small demo with OptimizedQuickSort, showing 12 stocks before and after sorting and True for the ranking check.](images/ref9.png)
*Ref 9: IDLE Shell output of the small demo with OptimizedQuickSort, showing 12 stocks before and after sorting and True for the ranking check.*

### Part 9: Screening 5,000 Stocks
Both sorts screened 5,000 stocks and printed the top 10 picks. Both found the same top 10 and the same 1,539 repeated scores. QuickSort took 9.90 ms to rank the list, and OptimizedQuickSort took 8.74 ms.

![Ref 10: IDLE Shell output of the 5,000-stock screening with both sorts, showing the top 10 picks, repeated scores, time, and True for the ranking check.](images/ref10.png)
*Ref 10: IDLE Shell output of the 5,000-stock screening with both sorts, showing the top 10 picks, repeated scores, time, and True for the ranking check.*

### Part 10: Growth Data
The growth test ran each sort on lists from 5,000 to 50,000 stocks, in steps of 5,000, with 41 trials per size. The QuickSort mean rose from 8.76 ms at 5,000 stocks to 147.48 ms at 50,000 stocks. The OptimizedQuickSort mean rose from 8.09 ms to 111.75 ms over the same sizes.

![Ref 11: IDLE Shell output of the QuickSort growth analysis, showing 41 trials for list sizes from 5,000 to 50,000 stocks.](images/ref11.png)
*Ref 11: IDLE Shell output of the QuickSort growth analysis, showing 41 trials for list sizes from 5,000 to 50,000 stocks.*

![Ref 12: IDLE Shell output of the OptimizedQuickSort growth analysis, showing 41 trials for list sizes from 5,000 to 50,000 stocks.](images/ref12.png)
*Ref 12: IDLE Shell output of the OptimizedQuickSort growth analysis, showing 41 trials for list sizes from 5,000 to 50,000 stocks.*

### Part 11: Order of Growth
The QuickSort graph of mean time against N log N has the trendline y = 0.0002x - 9.5566, with an R² of 0.988.

![Ref 13: Graph of QuickSort mean time against N log N, with the trendline y = 0.0002x - 9.5566 and R² of 0.988.](images/ref13.png)
*Ref 13: Graph of QuickSort mean time against N log N, with the trendline y = 0.0002x - 9.5566 and R² of 0.988.*

The OptimizedQuickSort graph has the trendline y = 0.0001x - 2.5612, with an R² of 0.9972.

![Ref 14: Graph of OptimizedQuickSort mean time against N log N, with the trendline y = 0.0001x - 2.5612 and R² of 0.9972.](images/ref14.png)
*Ref 14: Graph of OptimizedQuickSort mean time against N log N, with the trendline y = 0.0001x - 2.5612 and R² of 0.9972.*

Both R² values are close to 1, so both sorts grow close to O(N log N) on this data. From 5,000 to 50,000 stocks, N log N grows about 12.7 times. QuickSort's mean time grew about 16.8 times and OptimizedQuickSort's grew about 13.8 times. Neither grew near 100 times, which would be O(N²). QuickSort grew a little faster than N log N, which may be because of memory use and a slow run of 399.91 ms at 45,000 stocks.

### Part 12: Comparing the Two Sorts
OptimizedQuickSort was faster than QuickSort at all 10 sizes, about 8% faster at 5,000 stocks and about 24% faster at 50,000 stocks. Its R² is also higher. Its confidence intervals do not overlap QuickSort's from 15,000 stocks up, so its advantage at those sizes is clear. At 5,000 and 10,000 stocks the intervals overlap, so the difference there is not clear. For this screener, OptimizedQuickSort is the better choice because it is faster and more predictable.
