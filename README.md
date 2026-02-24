# AI Interview Agent

A sophisticated AI-powered interview platform built with Flask and vanilla JavaScript that provides an interactive, multi-round interview experience.

## Features

### For Candidates
- **Professional Landing Page**: Clean, email-inspired design
- **Multi-Round Interview Process**: 3 rounds of assessment
  - Technical MCQ Round (10 questions, 30 minutes)
  - Coding Challenge Round (10 questions, 30 minutes)  
  - Final Assessment Round (10 questions, 30 minutes)
- **Interactive Chat Interface**: AI-powered conversational experience
- **Real-time Scoring**: Immediate feedback and progress tracking
- **Review & Submit**: Review answers before final submission

### For Administrators
- **Admin Dashboard**: Complete control and monitoring tools
- **Bypass Controls**: Skip rounds for testing purposes
- **Debug Tools**: Session management and progress monitoring
- **Answer Hints**: View correct answers during testing
- **Progress Management**: Force completion and reset capabilities

## Technology Stack

- **Backend**: Python Flask
- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **AI Integration**: OpenAI GPT API for dynamic question generation
- **Session Management**: Flask sessions with secure handling
- **Responsive Design**: Mobile-friendly interface

## Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd agenttt
```

2. **Set up Python virtual environment**
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**
Create a `.env` file in the root directory:
```bash
OPENAI_API_KEY=your_openai_api_key_here
```

5. **Run the application**
```bash
python app.py
```

The application will be available at `http://localhost:5000`

## Usage

### Demo Mode (Candidate Experience)
1. Visit the landing page
2. Enter any email address
3. Select "Demo Mode" for the realistic candidate experience
4. Complete the three interview rounds
5. Review your performance on the completion page

### Admin Mode (Testing & Management)
1. Enter any email address
2. Select "Admin Mode" for testing capabilities
3. Use bypass controls, view hints, and manage the interview process
4. Access debug tools for session management

## Project Structure

```
agenttt/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (not tracked)
├── .gitignore            # Git ignore rules
├── templates/            # HTML templates
│   ├── landing.html      # Landing page
│   ├── index.html        # Main interview interface
│   └── completion.html   # Results page
└── static/               # Static assets
    ├── styles.css        # Main stylesheet
    ├── landing.css       # Landing page styles
    ├── completion.css    # Completion page styles
    └── python_script.js  # Frontend JavaScript
```

## Key Features Explained

### AI-Powered Question Generation
- Dynamic MCQ generation based on difficulty level
- Contextual coding challenges
- Adaptive questioning based on performance

### Secure Session Management
- Proper session initialization and cleanup
- State management across rounds
- Protection against session hijacking

### Professional UI/UX
- Clean, modern design
- Responsive layout for all devices
- Intuitive navigation and feedback

### Administrative Tools
- Complete interview process control
- Testing and debugging capabilities
- Performance monitoring and analytics

## Development

The application follows Flask best practices with clear separation of concerns:

- **Route handlers** manage HTTP requests and responses
- **Session management** handles user state across rounds
- **AI integration** provides dynamic content generation
- **Frontend JavaScript** manages interactive elements and AJAX calls

## Security Considerations

- Environment variables for sensitive data
- Session-based authentication
- Input validation and sanitization
- CORS protection and secure headers

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is for educational and demonstration purposes.

---

*Built with ❤️ for modern recruitment solutions*
