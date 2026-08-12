# Project documentation

## Overview

The project is a small Python application whose primary entry point is `app.py`. Image-processing behavior and supported inputs are defined directly in that file, while dependencies are listed in `requirements.txt`.

## Development checklist

Use a virtual environment, install dependencies, run the application locally, and add representative input/output fixtures before extending the processing pipeline. Document every transformation and its expected image mode, size, and output format.

## Operational considerations

Validate uploaded files, limit image dimensions and processing time, use temporary storage for intermediate files, and remove sensitive images after processing.
