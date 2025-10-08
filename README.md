# athelete_events_EDA


Overview
Load dataset into df.
Inspect shape and nulls using functions called on df.
Visualize distributions and relationships for height, weight, and age (histograms, KDEs, jointplots, pairplots, heatmap).
Aggregate and visualize medal counts (top teams, medal types, stacked bar).
Examine India-specific medal trends.
Key variables produced in the notebook: df, df_medal, df_medal1, df_g, df_s, df_b, df_medal_g, df_medal_s, df_medal_b, top_20, df_g_t, df_s_t, df_b_t, df_medal_g_t, df_medal_s_t, df_medal_b_t, df1, dfg, dfs, dfb, stacked_df, df_India, df_medal_India.

Requirements
Python 3.7+
pandas
numpy
matplotlib
seaborn
Jupyter Notebook / JupyterLab





The dataset contains many missing values (Height, Weight, Age, Medal). Many visualizations use .dropna(), which reduces sample size and can bias results.
Medal aggregations using count() count only non-null Medal entries — so results reflect only medal-winning records.
Athlete physical attributes

Height, Weight and Age distributions were plotted (histograms/KDEs). Expectation: most athletes cluster around sport-specific typical ranges; outliers present.
Pairplots and a correlation heatmap for Height, Weight, Age show only weak-to-moderate correlation between these variables (exact correlation values are in the heatmap).
Relationships

Jointplot of Weight vs Height shows the overall relationship and density; extreme values (very low/high) are visible and should be inspected for data errors.
Using pairplots with Medal as hue highlights differences in distributions for medalists vs non-medalists (but note reduced sample when dropna used).
Medal summary (top teams)

Top 20 teams by total medals are identified (df_medal / df_medal1).
Separate top-20 lists for Gold, Silver, Bronze were computed. Distribution differs by medal type (some teams have more golds relative to total).
A stacked bar DataFrame (stacked_df) combines Gold/Silver/Bronze counts for top teams to compare composition.
Country-specific analysis (India)

df_India and df_medal_India show how many medals India won per Olympic year; a barplot visualizes year-wise medal counts.
This highlights medal-winning years and relative peaks.
Caveats & limitations

dropna() calls remove rows across all columns — using column-specific dropna() is safer when focusing on a single variable.
Counting rows with Medal != NaN counts medal entries but can double-count if dataset records multiple events per athlete; consider deduplication if measuring unique athletes.
No normalization by number of athletes or events per country/year — raw medal counts favor larger delegations and more events.
Some seaborn functions (sns.distplot) are deprecated; consider sns.histplot/sns.kdeplot.
