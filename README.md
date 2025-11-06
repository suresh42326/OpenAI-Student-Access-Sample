# Azure OpenAI Python Sample

This is a sample Python application that demonstrates how to use Azure OpenAI API to interact with GPT models.

## Prerequisites

- Python 3.7 or higher
- An Azure OpenAI resource
- API key and endpoint from your Azure OpenAI resource
- **Note: Only the `gpt-5-mini` model is currently enabled for this project**

## Setup Instructions

1. **Clone or download this repository**

2. **Install required dependencies**

   ```bash
   pip install openai python-dotenv
   ```

3. **Configure environment variables**

   Create a `.env.local` file in the project root directory with the following variables:

   ```
   AZURE_OPENAI_ENDPOINT=your-endpoint-here
   AZURE_OPENAI_MODEL_NAME=your-model-name
   AZURE_OPENAI_DEPLOYMENT=your-deployment-name
   AZURE_OPENAI_API_KEY=your-api-key-here
   AZURE_OPENAI_API_VERSION=2024-12-01-preview
   ```

   Replace the placeholder values with your actual Azure OpenAI credentials.

4. **Run the application**

   ```bash
   python main.py
   ```

## Project Structure

- `main.py` - Main application file that calls Azure OpenAI API
- `.env.local` - Environment variables (not tracked in git)
- `.gitignore` - Git ignore file to exclude sensitive data

## Security Notes

- Never commit your `.env.local` file to version control
- Keep your API keys secure and rotate them regularly
- The `.gitignore` file is configured to exclude environment files

## Usage

The sample application sends a simple chat message to Azure OpenAI and prints the response. You can modify the messages in `main.py` to suit your needs.

## License

This is a sample project for demonstration purposes.
