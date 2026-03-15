# AI DDR Report Generator

## Overview
This project is an AI-powered system that converts building inspection documents into a structured Detailed Diagnostic Report (DDR).

The system analyzes:
- Site Inspection Reports
- Thermal Imaging Reports

It extracts key observations, identifies root causes, evaluates severity, and generates a professional diagnostic report.

## Features
- Multi-document AI analysis
- Automatic issue extraction
- Root cause identification
- Severity classification
- Recommended actions
- Structured DDR PDF generation

## Workflow

User uploads inspection + thermal reports

↓

Documents sent to AI model (Gemini)

↓

AI extracts observations and thermal anomalies

↓

System structures findings into DDR format

↓

Final PDF report generated for client use

## Technologies Used

HTML / JavaScript  
Google Gemini API  
PDF generation (jsPDF)  
AI Prompt Engineering

## Limitations

- Image-to-observation mapping is basic
- Depends on document clarity
- Does not replace physical inspection

## Future Improvements

- Computer vision for automatic image placement
- Vector database for past inspections
- Dashboard for multi-property analysis
- Integration with engineering databases
