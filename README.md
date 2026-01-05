# Unsupervised Audio Clustering: Exploring the Diversity of Cat Meows

<img src="https://github.com/sun712k/cat-vocalization-clustering/blob/main/image/Spectogram.png" alt="Image" width="50%">

### Project Overview
The primary objective of this project is to discern the various distinct vocalizations made by my cat, focusing specifically on meow sounds. After extracting audio features and conducting PCA, three clustering methods—K-means, Hierarchical clustering, and MeanShift—were employed for unsupervised learning. Initially, the clustering results were unsatisfactory, as it was challenging to identify a single optimal clustering method, and clusters contained diverse sounds. However, manually identified similar sounds consistently are clustered together across all methods, resulting in the identification of 11 distinct sounds agreed upon unanimously. Despite this, variations within clusters were noted, indicating the necessity for improved categorization methods. Additionally, around 300 audio files remained unclustered, underscoring the need for enhanced techniques. Future efforts will focus on refining clustering methods and exploring alternative approaches for effectively capturing cat vocalization nuances.

### Data Collection
While cats produce various sounds such as purring, chirping, trilling, and hissing, this project focuses solely on investigating meow sounds. The goal is to determine how many distinct meows my indoor cat produces on an ordinary day. A total of 17 hours of cat vocalizations were recorded, encompassing nearly a full day's worth of activity excluding sleeping hours. The raw audio recordings were subsequently segmented into individual meows, resulting in a dataset comprising 376 distinct audio files. Additionally, an Excel spreadsheet was utilized to store the file names along with contextual information for potential further analysis. 

<img src="https://github.com/sun712k/cat-vocalization-clustering/blob/main/image/longest%20meows.png" alt="Image" width="50%">

### Model and Evaluation
Initially, K-means clustering was employed as a preliminary approach to gain insights into the data's general patterns. However, further evaluation revealed that traditional clustering metrics like silhouette score and Davies-Bouldin score were not indicative of the clustering quality, especially given the unique characteristics of the dataset. Calinski-Harabasz Score, suggested that Hierarchical clustering performed comparatively better in defining clusters. However, upon closer inspection of the audio samples within clusters, it was found that none of the clustering methods provided satisfactory results. Many sounds within clusters seem dissimilar, and the clustering did not accurately capture the diversity of vocalizations exhibited by the cats.

<img src="https://github.com/sun712k/cat-vocalization-clustering/blob/main/image/Kmeans_cluster.png" alt="Image" width="70%">
<img src="https://github.com/sun712k/cat-vocalization-clustering/blob/main/image/Hierarchy_dendrogram.png" alt="Image" width="70%">

To validate the clustering efficacy, manual identification of similar sounds was performed. Surprisingly, it was observed that all clustering methods consistently grouped manually identified similar sounds into the same clusters. Consequently, a criterion was established to designate sounds as distinct only if all clustering methods unanimously agreed on their categorization.


### Conclusion
The final voting clustering process identified 11 distinct sounds out of a total of 43 audio files that were unanimously agreed upon by all clustering methods. However, several sounds within clusters exhibited differences, indicating the need for improved clustering methods or feature extraction techniques. Moving forward, further data collection efforts will be undertaken to enhance the clustering performance. Additionally, alternative methods for feature extraction and dimensionality reduction such as t-SNE, can be explored to better capture the underlying patterns in the data. Continued research and experimentation are essential for developing robust methodologies for categorizing and understanding the complexity of cat vocalizations.
