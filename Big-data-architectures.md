# Lambda architecture.
* Problem it solves - latency — 
  if batch processing takes a few hours, a query may return results that are several hours old. Ideally, you would like to get some results in real time 
  (perhaps with some loss of accuracy), and combine these results with the results from the batch analytics.
* The lambda architecture addresses this problem by creating two paths for data flow. All data coming into the system goes through these two paths:
  A batch layer (cold path) stores all of the incoming data in its raw form and performs batch processing on the data. The result of this processing is 
  stored as a batch view.
  A speed layer (hot path) analyzes data in real time. This layer is designed for low latency, at the expense of accuracy.

![image](https://github.com/satyamsingh1004/Data-Engineering/assets/18613788/9fc9dab2-f0e5-4f2e-b39e-1fa8d7fb9056)

* Eventually, the hot and cold paths converge at the analytics client application. If the client needs to display timely, yet potentially less accurate data in real time, it will acquire its result from the hot path. Otherwise, it will select results from the cold path to display less timely but more accurate data. In other words, the hot path has data for a relatively small window of time, after which the results can be updated with more accurate data from the cold path.

* The raw data stored at the batch layer is immutable.

* Drawback - A drawback to the lambda architecture is its complexity. Processing logic appears in two different places — the cold and hot paths — using different frameworks. This leads to duplicate computation logic and the complexity of managing the architecture for both paths.

# Kappa architecture
* It has the same basic goals as the lambda architecture, but with an important distinction: All data flows through a single path, using a stream processing system.

![image](https://github.com/satyamsingh1004/Data-Engineering/assets/18613788/b3dcb5e8-0c38-43d3-b5e3-a1b063bd25e6)


