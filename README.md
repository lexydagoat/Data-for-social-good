# Data-for-social-good
My project for Unit 3 APCSA
# UserStory-project

This project uses enhaned for loops and uses codes to help find data for a user story. 

# Unit 2 - Data for Social Good Project

## Introduction

Software engineers develop programs to work with data and provide information to a user. Each user has different needs based on the information they are looking for from data. Your goal is to create a data analysis program for your user that stores and analyzes data to provide the information they need.

## Requirements

Use your knowledge of object-oriented programming, one-dimensional (1D) arrays, and algorithms to create your data analysis program:
- **Write a class** – Write a class to represent your user or business and store and analyze their data with no-argument and parameterized constructors.
- **Create at least two 1D arrays** – Create at least two 1D arrays to store the data that your user needs information about.
- **Write a method** – Write a method that finds or manipulates the elements in a 1D array to provide the information your user needs.
- **Implement a toString() method** – Write a toString() method that returns general information about the data (for example, number of values in the dataset).
- **Document your code** – Use comments to explain the purpose of the methods and code segments and note any preconditions and postconditions.

## User Story 

As an acadmey member for the Grammys I want to analyze spotify charts so I can determine the potential grammy winners.

## Dataset 

Dataset: https://www.kaggle.com/datasets/ambaliyagati/spotify-dataset-for-playing-around-with-sql
- **Genre** (String) - genre of the song
- **Artists** (String) - name of the artists for their grammy winning song
- **Name** (String) - name of the grammy winning song
## UML Diagram 

![UML Diagram for my project](UmlDiagram.png) 

## Description 
For my project, we built a program that lets users explore a dataset of popular songs from 2024–2025 and view our predicted Grammy winner. We stored the data in ArrayLists and used a Song class with a constructor and instance variables to track each song’s title, artist, genre,and  streams. All Song objects were kept in one ArrayList, which allows the program to loop through them efficiently. Using a Scanner, the user can select which song information they want to view, and the program displays it with simple conditional logic.
