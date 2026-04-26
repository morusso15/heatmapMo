# ARR Weighted Customer Heatmap

Interactive geographic visualization of customer ARR data pulled from HubSpot.

## Overview

This project builds an automated pipeline that syncs company data from HubSpot,
geocodes company addresses, and visualizes the results on an interactive global heatmap.

The tool was designed to help sales, support, and operations teams quickly understand
where customers are located and how Annual Recurring Revenue (ARR) is distributed geographically.

## Architecture

HubSpot CRM  
↓  
Google Apps Script (scheduled data sync)  
↓  
Google Sheets dataset  
↓  
Next.js API route  
↓  
React map visualization  
↓  
Vercel deployment  

## What I Built

- HubSpot API integration for syncing company records
- Automated data pipeline using Google Apps Script
- Address geocoding using Google Maps API
- Next.js backend API for serving the dataset
- React interactive map displaying ARR-weighted company markers
- Deployment and CI through Vercel

## Features

- Automated CRM data ingestion
- Address geocoding pipeline
- ARR-weighted company visualization
- Interactive company markers
- Direct links to HubSpot records

## Tech Stack

- React
- Next.js
- TypeScript
- Google Apps Script
- Google Sheets API
- HubSpot API
- Vercel

## Video Demo

https://github.com/user-attachments/assets/b9b1871a-afad-4135-bffc-e31eaea54d2e

## Author

Mo Russolillo  
Colorado School of Mines  
Technical Operations & Systems Engineering
