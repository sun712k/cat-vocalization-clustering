# Cat Vocalizations Clustering: Exploring the Diversity of Cat Meows

## Project Overview
The primary objective of this project is to discern the various distinct vocalizations made by my cat, focusing specifically on meow sounds. After extracting audio features and conducting PCA, three clustering methods—K-means, Hierarchical clustering, and MeanShift—were employed for unsupervised learning. Initially, the clustering results were unsatisfactory, as it was challenging to identify a single optimal clustering method, and clusters contained diverse sounds. However, manually identified similar sounds consistently are clustered together across all methods, resulting in the identification of 11 distinct sounds agreed upon unanimously. Despite this, variations within clusters were noted, indicating the necessity for improved categorization methods. Additionally, around 300 audio files remained unclustered, underscoring the need for enhanced techniques. Future efforts will focus on refining clustering methods and exploring alternative approaches for effectively capturing cat vocalization nuances.

### Data Collection
While cats produce various sounds such as purring, chirping, trilling, and hissing, this project focuses solely on investigating meow sounds. The goal is to determine how many distinct meows my indoor cat produces on an ordinary day. A total of 17 hours of cat vocalizations were recorded, encompassing nearly a full day's worth of activity excluding sleeping hours. The raw audio recordings were subsequently segmented into individual meows, resulting in a dataset comprising 376 distinct audio files. Additionally, an Excel spreadsheet was utilized to store the file names along with contextual information for potential further analysis. 

### Model and Evaluation
