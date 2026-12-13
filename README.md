# Unsupervised learning for demographics-based customer segmentation

*A project I did as part of a Udacity nanodegree.*

The goal is to analyze the demographics of the general population in Germany and compare with a mail-order company's customer base to segment audiences.

The data is provided by Bertelsmann Arvato in the form of four proprietary files, which will not be shared here. On the one hand, we have a dataset with demographic data on the general population of Germany. On the other hand, we have a dataset with demographic data on the customers of a mail-order company. Furthermore, we have two additional files containing detailed information on all the attributes that make up the datasets.

First, we perform a very thorough cleaning of the two datasets containing demographic information. Next, we perform dimensionality reduction using Principal Component Analysis on the general population dataset. Finally, we fit a k-means clustering model with the reduced dataset. We map the mail-order company's customers to the segments obtained from the previous clustering and analyze which clusters are over- or under-represented. This is useful for determining which segments of the population the company should target.
