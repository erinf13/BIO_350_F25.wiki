## Biological analysis 

* ### Amplicon sequencing vs. Whole genome sequencing 
  * **Amplicon sequencing:** the examination of genetic variations in targeted genomic regions using polymerase chain reaction (PCR) to amplify specific DNA fragments of interest. 
    * These fragments are amplicons or “markers.” Amplicons are then compared with an existing database to determine which bacterial organisms the sequences came from.  
    * Can be used to target regions of the genome that are found in cancer, inherited diseases, and pathogen detection.  
    * More cost and time-efficient than whole genome sequencing by focusing only on the regions of interest, allowing for higher sensitivity and deeper sequencing of those targets.  
  * **Whole genome sequencing:** the sequencing of the entire genetic code of an individual. 
    * Allows for the identification of genetic mutations and inherited traits and conditions, allowing for more accurate diagnoses and treatments. 
    * Provides high-resolution, base-by-base view of the genome 
    * Captures both large and small variants that might be missed with targeted approaches 
    * Ideal for discovery applications, such as identifying causative variants and novel genome assembly 
    * Delivers large volumes of data in a short amount of time
 * ### DNA barcoding 
   * A method of identifying species using a short, standardized DNA sequence from a specific gene.  
   * Every species has its own barcode and is used to ID an unknown.  
   * Barcodes are obtained by extracting a small sample of DNA from a known individual specimen, amplifying a specific gene segment using PCR, and sequencing the DNA fragments.  
 * ### Diversity metrics - Alpha vs. beta diversity metrics 
   * Ecological diversity is measured using metrics such as species richness, Shannon index (evenness and richness), and Simpson’s index (relative abundance) to quantify the number of species and their relative abundance within a community. These metrics are categorized by scale (alpha, beta, gamma) and/or components of diversity they represent (richness, evenness, and dominance).  
   * **Alpha diversity:** Diversity within a single, specific area or community.  
     * Used to assess the diversity within a habitat and considers both the count of species and how evenly they are distributed.  
   * **Beta diversity:** The variation in species compositions between two or more ecosystems.  
     * Represents the dissimilarity or turnover in species between local communities.  
     * Used to understand how external factors such as habitat fragmentation and climate change affect species distributions.  

## Data analysis 

* ### Extrapolation/normalizing data 
   * **Extrapolation:** a technique used to estimate or predict values beyong the original range of a dataset by extending a trend or pattern 
     * Commonly performed using linear or polynomial regression to predict future outcomes 
     * Includes extending a line of best fit for linear trends or fitting a curve for non-linear relationships.  
   * **Normalizing data:** organizing data and transforming data into a common scale that makes it easier to compare, analyze, and process. 
     * Scales data to a standard range (such as 0 to 1), to prevent variables with large values from dominating those with smaller values 
     * Makes data more accurate, consistent, and reliable 
     * Improves performance of analytical models  
* ### Lag analysis 
   * A statistical method used in time series analysis to examine the relationship between a variable and its past values, or between two different variables at different time intervals 
   * It identifies how a current value is affected by its past values 
   * Crucial for forecasting and understanding temporal patterns (seasonality, etc.) 

## Modeling concepts 

* ### Generalized mixed effect model 
   * Extends generalized linear model (GLM) to handle non-independent, clustered data 
     * GLM is the base model that handles non-normally distributed response variables and links them to predictors via a link function  
   * Incorporates both fixed effects and random effects 
   * Models various response variable distributions and account for hierarchical or group structures in data 
* ### Linear mixed effect model 
   * Used for normally distributed continuous data including fixed and random effects to account for grouping  
   * Models the relationship between a response variable and predictors, accounting for the correlation between data points from the same group 
* ### Allometric scale model 
   * Used to describe how the physiological, anatomical, and behavioral characteristics of an organism change in relation to its body size 
   * Helps to explain relationships such as the scaling of species abundance, population density, and home-range size with body size 
   * Useful when studying metabolism rates in proportion to body mass 
* ### Linear vs. logistic regression  
   * **Linear:** used for predicting continuous numerical values 
     * Fits a straight line to the data to model a continuous relationship 
     * Assumes a linear relationship between independent and dependent variables 
     * Outputs a specific numerical value 
   * **Logistic:** used for predicting the probability of a categorical outcome 
     * Uses an S-shaped curve to model the probability of an event (often a binary one such as true/false, yes/no)  
     * Assumes a linear relationship between independent variables and the log-odds of the outcome 
     * Outputs a probability between 0 and 1 
* ### Nonlinear regression 
   * A method used for determining the relationship between the dependent and group of independent variables. 
   * Can develop models with arbitrary relationships between dependent and independent variables 
   * Offers more flexibility than a linear regression by allowing the use of different types of curves to fit the data, achieved through iterative estimation algorithms 
* ### Random Forests 
   * A machine learning algorithm that improves accuracy and robustness by creating a large “forest” of decision trees instead of relying on a single one 
   * The algorithm creates multiple subsets of the original data and random subsets of features, helping to reduce overfitting  
   * Can easily provide an estimate of which features are most important for prediction 
* ### Cross-validation and accuracy of model 
   * **Cross-validation:** a resampling procedure used to assess how well a model will generalize to an independent dataset 
     * Tests multiple, independent subsets (folds) of the data to reduce overfitting 
     * Provides a more robust estimate of the model’s performance on unseen data 
     * Averaging the results from multiple folds gives a more stable and less biased estimate of the model’s true performance compared to a single split 
   * **Accuracy of the model:** used to quantify the performance of a classification model, representing the proportion of correctly classified instances out of the total number of instances 

   
