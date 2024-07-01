https://www.1point3acres.com/bbs/thread-469408-1-1.html

## 概括性质面经 + 对应资料

这一趴就是按内容来划分的面试问答和资料准备了。我会尽量回忆一些被问过的高频问题以及挂了之后的自己找的学习资源和资料（没错，是挂了之后(╯□╰ )）。由于 intern 和 fulltime 的面试内容其实差别并不大，所以这里不做刻意区分，只以 title 来划分一般的面试内容：

### Data Scientist (偏算法)
**介绍**: 
一般意义上的 Data Scientist，需要承担研究、优化算法或支持组内其他与数据相关的业务。

**面试内容**:
- Machine learning 算法（较细致和具体）
- 统计
- Online python coding test
- SQL（不多）

### Data Scientist (偏产品)
**介绍**: 
以 FB 的 DS-analytics 岗位为代表的产品分析方向的 Data Scientist，介乎于 DA 和硬核 DS 之间的一个职位。

**面试内容**:
- Machine learning 算法（中等难度）
- 统计
- 产品 case 分析
- Online SQL/Python coding test
- A/B testing

### Data Analyst
**介绍**: 
和上一个 DS 比较相似，但更加少了些算法的问题，多了些具体情景的 SQL 的 Online coding test 和 case。

**面试内容**:
- 简单的 Machine learning 算法问答（有的没有）
- 统计
- 必考 SQL
- 产品 case 分析
- Product sense
- A/B testing

### 总结
所以总结一下，大致有以下内容需要认真准备：
- Machine Learning
- 统计、概率与 A/B testing
- Online coding (Python + R)
- SQL
- Product sense

接下来我逐个来说，最后再做个大总结。


```markdown
## Machine Learning

### 1. 常见面试问题

1. **What is overfitting? / Please briefly describe what is bias vs. variance.**
2. **How do you overcome overfitting? Please list 3-5 practical experience. / What is 'Dimension Curse'? How to prevent?**
3. **Please briefly describe the Random Forest classifier. How did it work? Any pros and cons in practical implementation?**
4. **Please describe the difference between GBM tree model and Random Forest.**
5. **What is SVM? What parameters you will need to tune during model training? How is different kernel changing the classification result?**
6. **Briefly rephrase PCA in your own way. How does it work? And tell some goods and bads about it.**
7. **Why doesn't logistic regression use R²?**
8. **When will you use L1 regularization compared to L2?**
9. **List out at least 4 metrics you will use to evaluate model performance and tell the advantage for each of them. (F1 score, ROC curve, recall, etc.)**
10. **What would you do if you have > 30% missing value in an important field before building the model?**

以上是我整理出来的被问到的差不多 Top 10 的问题，至于回答的深度可以因人而异或者因岗位难度而已，简单的讲一讲概念，难的可能会发散到深一些的矩阵计算和算法原理。

- 如果以上的问题你还有都不懂的问题，那可能需要多下一番功夫了；
- 如果你大致能听懂问题，但是静下心来问自己，然后让自己回答一下，哪怕是有一点不清楚，我也建议：去花一个下午坐在那里找所有相关的资料，落到文字层面的东西，整成一个小专题，有段落摘抄有笔记有链接。然后在理解之后再确保自己可以非常简明扼要的在电面中用英语流利表达。这很重要，懂，和能让别人觉得你懂是两回事。所以面试前顺口条也是很推荐的（打辩论的职业病，会心里面准备一篇小的短稿件方便做答）。

我自己已经整理了大多部分的内容，但是我不打算发到平台上来，因为直接给鱼基本上就不会学拿杆了，而不拿杆的基本上面试都会被摁在地上摩擦，因为很容易露馅。如果哪位同学有非常具体的问题想问的话，可以留言或者顶大米，我会定期回复的。

### 2. 相关资料准备

1. **Coursera 上 Andrew Ng 的 Machine Learning 课程**（[课程链接](https://www.coursera.org/learn/machine-learning)）
   - 算得上考古级别的课程了，内容有些老旧但是很经典，很适合商学院 BA 专业的从 0 开始补齐 ML 的背景知识。
2. **15 hours of expert ML videos**（[视频链接](https://www.dataschool.io/15-hours-of-expert-machine-learning-videos/)）
   - 我没看完，只选了自己想看的了解了一些。
3. **《ISLR》**（[免费链接直通车](http://faculty.marshall.usc.edu/gareth-james/ISL/ISLR%20Sixth%20Printing.pdf)）
   - 入门神书不解释，可惜我第一本看的不是它，所以后来大多当作工具书用了，需要的时候才查阅一下。
4. **《Practical Statistics for Data Scientists: 50 Essential Concepts》**
   - 很实用的一本书，专讲一些细小知识，不深但是读完会感觉多了些对 ML 的理解。
```