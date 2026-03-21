# The Merchant of Venice Text Extraction with LangExtract

This notebook demonstrates extracting characters, emotions, and relationships from Shakespeare's *The Merchant of Venice* using the LangExtract library.

## Overview

The notebook walks through the process of:

1.  **Setup**: Installing `langextract` and configuring your Gemini API key.
2.  **Define Extraction Task**: Setting up the prompt and providing high-quality examples for the extraction model.
3.  **Extract from Sample Text**: Running `langextract` on a famous monologue from Shylock.
4.  **Interactive Visualization**: Generating an interactive HTML visualization of the extracted entities.
5.  **Try Your Own Text**: Demonstrating how to use the extraction on custom input text.

## Setup

To run this notebook, you need to:

1.  **Install LangExtract**: Execute the `!pip install -q langextract` cell.
2.  **Set up Gemini API Key**: Obtain a Gemini API key from [AI Studio](https://aistudio.google.com/app/apikey) and enter it when prompted in the `api_key` cell.

## Running the Examples

Simply run all the cells in order. The notebook provides examples for:

*   **Simple Extraction**: See the `simple_extraction` cell for an example of extracting entities from a given text.
*   **Visualization**: The `visualization` cell will generate an interactive HTML output that you can view directly in Colab, or save to a file using the `save_viz` cell.
*   **Custom Text**: The `experiment` cell allows you to easily plug in your own text and see the extractions.

## Files Generated

*   `merchant_of_venice.jsonl`: A JSONL file containing the extracted data.
*   `merchant_of_venice_visualization.html`: An interactive HTML file visualizing the extractions, which can be downloaded and viewed in a browser.

Thank you for checking out!
