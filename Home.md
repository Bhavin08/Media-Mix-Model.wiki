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
