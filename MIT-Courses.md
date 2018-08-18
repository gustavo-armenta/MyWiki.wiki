* [Introduction to Algorithms](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/lecture-videos/)
* [Introduction to Algorithms SMA](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-046j-introduction-to-algorithms-sma-5503-fall-2005/video-lectures/)
* [Design and Analysis of Algorithms](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-046j-design-and-analysis-of-algorithms-spring-2015/lecture-videos/)
* [Performance Engineering](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-172-performance-engineering-of-software-systems-fall-2010/video-lectures/)
* [Advanced Data Structures](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-851-advanced-data-structures-spring-2012/lecture-videos/)
* [Artificial Intelligence](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-034-artificial-intelligence-fall-2010/lecture-videos/)

### 1-D Peak
```
if a[n/2] < a[n/2-1] then func(a[0], a[n/2-1])
else if if a[n/2] < a[n/2+1] then func(a[n/2+1], n)
else return a[n/2]
```

### 2-D Peak
```
find max in middle column
if a[r][c] < a[r][c-1] then repeat with left matrix
else if a[r][c] < a[r][c+1] then repeat with right matrix
else return a[r][c]
```

### Document Distance or Document Vectors
```
Compare distance between 2 documents (how similar the docs are)
Create a dictionary of words and frequency for each doc
Use a math function to calculate the angle between vectors
```