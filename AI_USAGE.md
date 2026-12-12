# AI Usage - Lab 2

## General AI Usage

ChatGPT (GPT 6.2) was used to assist with Python and R coding, data analysis, visualization, troubleshooting, and reproducibility testing. AI was also used to explain commands, interpret error messages, and assist with documentation. Suggested code was reviewed and tested in the appropriate environments. The analysis results were verified by comparing the calculated values between Python and R.

## Example 1 - Python Bar Graph

Prompt: "Can you provide the basic structure of Python code for creating a bar graph and explain what each part of the code does?"

AI explained how to create a bar graph using matplotlib and the purpose of each part of the code. This included displaying the mean cholesterol values by sex, labeling the axes, and adding a title. I asked for an explanation to better understand the structure of the code and how it applied to my analysis. I accepted the suggested approach and verified the graph by running the code and comparing the displayed results with the calculated mean cholesterol values.

## Example 2 - R Environment Reproducibility

Prompt: "I attempted to restore the R environment using `renv::activate()` followed by `renv::restore()`, but received the error that the project had not been activated yet. What does this error mean, and how can I resolve it?"

AI explained that the R environment was not being activated properly and suggested using `renv::load(project = getwd())` to load the project environment directly. Before running the suggested command, I verified that the working directory was correct using `getwd()`.

I accepted the suggested solution and successfully restored the packages from `renv.lock`. I verified the restoration using `renv::status()`, which reported no issues. Reproducibility was further verified by successfully executing the R code chunks and rendering the R Markdown notebook to PDF. 