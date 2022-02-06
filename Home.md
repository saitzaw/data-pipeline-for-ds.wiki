# Collaboration of Data Folks

Organize Python and R for data analysis 
- Design the folder structure for Notebooks and scripts 
- Automation process for data pipeline
- Collection of Mathematical model as python or r code  

# Data pipeline developing using Docker image 
- if another project using same airflow and postgresql image, it will be doom
- I don't find the solution yet to separate the dev projects in local with two airflow with same version. 
1. change the postgresql is not working 13 to 12 for one airflow based project
2. using the postgres-13:alpine (it is also fail to load the airflow)
