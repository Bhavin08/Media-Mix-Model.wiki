Welcome to the Media-Mix-Model wiki!

Load required packages

    library(tidyverse)
    library(readxl)
    library(ggplot2)
    library(ISLR)
    library(modelr)
    library(broom)
    library(lubridate)
    library(scales)
    library(gridExtra)
    library(janitor)
    library(broom)
    library(plot)
    library(plotly)
    library(corrplot)
    library(ggcorrplot)
    library(GGally)
    library(corrr)
    library(corrplot)
    library(mvoutlier)
    library(car)
    library(lm.beta)
    library(survival)
    library(lattice)
    library(Formula)
    library(mctest)


Load required data set (Media Data, Weather Data & Unemployment Data)

    media_data = read.csv("/Users/bhavinghoghari/Desktop/Pace University/Sem 2 other Tasks/Group m Competetion/Pace University Data/CSV Files/Case Competition Media and Sales Data V2.csv", header = T, sep = ",")
    weather_data = read.csv("/Users/bhavinghoghari/Desktop/Pace University/Sem 2 other Tasks/Group m Competetion/Pace University Data/CSV Files/Weather Data.csv", header = T, sep = ",")
    unemployment_data = read.csv("/Users/bhavinghoghari/Desktop/Pace University/Sem 2 other Tasks/Group m Competetion/Pace University Data/CSV Files/Unemployment Rate.csv", header = T, sep = ",")

Change date format for media, weather and unemployment dataset using library(lubridate)

    media_data$Period = mdy(media_data$Period)
    weather_data$weeks = mdy(weather_data$weeks)
    unemployment_data$Period = mdy_hm(unemployment_data$Period)

Create media data set - filter out by product for Alpha V5, Nomad & Soft Fusion

      #Alpha v5
    alphaV5_media_data = media_data %>% 
      filter(Product == "Alpha v5")
      #Nomad
    nomad_media_data = media_data %>% 
      filter(Product == "Nomad")
      #Soft Fusion
    softFusion_media_data = media_data %>% 
      filter(Product == "Soft Fusion")

Create Total Sales and Media Spend by product data set

      # Total Sales
    total_sales_by_product = media_data %>% 
      filter(VariableName == "Sales") %>% 
      group_by(Product) %>% 
      summarise(total_sales = sum(VariableValue))

      # Total Media Spend
    total_media_spend_by_product = media_data %>% 
      group_by(Product) %>% 
      filter(str_detect(VariableName, 'Spend')) %>% 
      summarise(total_media_spend = sum(VariableValue))

Ploting total sales and media spend

    ggplot(total_sales_by_product, aes(x = Product, y = total_sales, fill = Product)) +
      geom_col(alpha = 0.6, width = 0.6) +
      geom_col(data = total_media_spend_by_product, # ploting media spend within the spend bar
               aes(x = Product, 
                   y = total_media_spend), width = 0.4) + 
      geom_text(aes(label = dollar(total_sales)), vjust = -0.8) +
      scale_y_continuous(labels = scales::comma) +
      labs(title = "Total Sales By Product", 
           subtitle = "And Media Spend", 
           x = "", y = "Sales") +
      theme_minimal()

![Total Sales By Product](graphs/Total Sales By Product.png)

Total sales over period by product

    total_sales_by_product_over_period = media_data %>% 
      group_by(Period, Product) %>% 
      filter(VariableName == "Sales") %>% 
      summarise(total_sales = sum(VariableValue))