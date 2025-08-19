# SAFE Document Generator

A Flask web application that allows users to input their information and automatically generate personalized SAFE (Simple Agreement for Future Equity) documents. **Now optimized for Vercel deployment!**

## Features

- Web-based form for user input (name, email, investment amount)
- Automatic replacement of placeholders in SAFE.docx:
  - `[NAME]` - User's full name
  - `[EMAIL]` - User's email address
  - `[VALUE]` - Investment amount in USD (formatted with currency)
  - `[DATE]` - Current date in format "5th August, 2025"
- Export to both DOCX and PDF formats
- Clean, responsive web interface
- Serverless architecture for easy deployment

## Deployment to Vercel

### Prerequisites
1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

### Deploy to Vercel
1. Login to Vercel:
```bash
vercel login
```

2. Deploy the application:
```bash
vercel
```

3. Follow the prompts:
   - **Set up and deploy?** `Y`
   - **Which scope?** Choose your account
   - **Link to existing project?** `N` (for first deployment)
   - **What's your project's name?** `safemaker` (or your preferred name)
   - **In which directory is your code located?** `./`

4. Your app will be deployed and you'll get a URL like: `https://safemaker-xxx.vercel.app`

### Local Development

1. Make sure your `SAFE.docx` file is in the project root directory
2. Run the Flask application locally:
```bash
python app.py
```
3. Open your web browser and go to `http://localhost:5000`

## Requirements

- Python 3.7+
- Flask
- python-docx
- reportlab

## Usage

1. Fill in the form with:
   - Your full name
   - Your email address
   - Your investment amount in USD
2. Click "Generate SAFE Documents"
3. Download both DOCX and PDF files directly in your browser

## File Structure

```
safemaker/
├── api/
│   └── index.py          # Serverless Flask application
├── templates/
│   ├── base.html         # Base template
│   └── index.html        # Form page with JavaScript
├── SAFE.docx             # Template document with placeholders
├── vercel.json           # Vercel deployment configuration
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Placeholder Format

The application looks for these placeholders in your SAFE.docx file:
- `[NAME]` - Will be replaced with the user's name
- `[EMAIL]` - Will be replaced with the user's email
- `[VALUE]` - Will be replaced with the investment amount (e.g., $50,000.00)
- `[DATE]` - Will be replaced with current date (e.g., "5th August, 2025")

## Generated Files

The application generates:
- `SAFE_modified_[Name].docx` - Editable Word document (downloaded via browser)
- `SAFE_modified_[Name].pdf` - Print-ready PDF document (downloaded via browser)

## Development Notes

- **Serverless Architecture**: Optimized for Vercel's serverless functions
- **No File Storage**: Files are generated in-memory and downloaded directly
- **PDF Generation**: Uses ReportLab for serverless-compatible PDF generation
- **Automatic Date**: Uses current date automatically
- **Currency Formatting**: Investment amounts formatted with proper notation

## PDF Generation

The application now includes full PDF generation capability using ReportLab:
- ✅ Serverless-compatible (no external dependencies)
- ✅ Professional document formatting
- ✅ Identical content to DOCX version
- ✅ Ready for printing and signing

## Commands Summary

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy to Vercel
vercel

# Local development
python app.py
```
