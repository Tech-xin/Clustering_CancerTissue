# Clustering_CancerTissue
基于 5,000 张结直肠癌组织切片的医学影像数据，提取多种深度网络特征（PathologyGAN、ResNet50、InceptionV3、VGG16），通过无监督聚类方法对组织类型进行建模与分析，评估不同特征表示和聚类算法在医学图像分类任务中的表现差异。

技术亮点

高维特征处理与降维优化：针对四类深度网络特征（最高 4096 维），分别应用 PCA 与 UMAP 将数据压缩至 100 维，兼顾信息保留与计算效率。
多聚类算法实现与调优：实现并比较 K-Means、Gaussian Mixture Model、层次聚类、Louvain 社区发现 四种无监督学习方法，调节聚类数、初始化方式与距离度量等参数以优化结果。
双指标性能评估体系：结合 V-measure（外部指标，利用已知标签）与 Silhouette Score（内部指标，无标签评估）多维度衡量聚类效果。
可视化与结果解释：使用 Matplotlib 绘制聚类分布、类别比例图和性能热力图，快速洞察特征与模型表现的关联。
医学影像分析价值：验证了 ResNet50+UMAP+层次聚类 在类内一致性与类间分离度上的优势，为医学影像无监督分析中的模型选择提供可复用参考方案。

Project Background

Based on a dataset of 5,000 colorectal cancer tissue patches, multiple deep neural network feature representations (PathologyGAN, ResNet50, InceptionV3, VGG16) were extracted. Unsupervised clustering methods were then applied to model and analyze tissue types, evaluating the performance differences of various feature representations and clustering algorithms in medical image classification tasks.

Technical Highlights

High-Dimensional Feature Processing and Dimensionality Reduction: Processed four types of deep network features (up to 4,096 dimensions) using PCA and UMAP to reduce them to 100 dimensions, balancing information retention with computational efficiency.
Implementation and Optimization of Multiple Clustering Algorithms: Developed and compared K-Means, Gaussian Mixture Model, Hierarchical Clustering, and Louvain Community Detection, tuning parameters such as cluster numbers, initialization methods, and distance metrics for optimal results.
Dual-Metric Performance Evaluation Framework: Combined V-measure (extrinsic metric using known labels) and Silhouette Score (intrinsic metric without labels) for multidimensional assessment of clustering quality.
Visualization and Interpretability: Created cluster distribution plots, class proportion charts, and performance heatmaps with Matplotlib to provide clear insights into the relationships between features and model performance.
Value in Medical Image Analysis: Validated the superiority of ResNet50 + UMAP + Hierarchical Clustering in achieving high intra-cluster consistency and inter-cluster separation, offering a reusable reference for model selection in unsupervised medical image analysis.
