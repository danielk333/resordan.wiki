## Description

The user has one day of raw data from Eiscat and wants to analyse it and retrieve a list of detections corresponding to objects passing through the radar beam that day.

## Step 1 - Get Data

This use requires a folder of [[Eiscat-raw-data]] available on the local filesystem.

Eiscat raw data may be downloaded from [[https://portal.eiscat.se/schedule/]]

## Step 2 - Convert Data

Ahead of running the analysis, [[Eiscat-raw-data]] needs to be converted into [[GMF-In]]. Use the [[eiscat2drf]] tool for this. Note that this is a time consuming process.

## Step 3 - Run Analysis

Use the [[analyzegmf]] script to run the analysis.

