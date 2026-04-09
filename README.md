# Research AI Agent

A powerful Next.js application that creates an autonomous research AI agent capable of completing complex research missions with minimal user intervention.

## Features

- **Autonomous Research**: AI agent breaks down research missions into logical steps and executes them systematically
- **Web Search Integration**: Powered by Tavily API for comprehensive web research
- **AI-Powered Analysis**: Uses OpenAI GPT-4 for task planning, content synthesis, and report generation
- **Real-time Progress**: Live updates on research progress with detailed step tracking
- **Professional Reports**: Structured output with proper citations and source references
- **Export Capabilities**: Download or copy research results in multiple formats

## Tech Stack

- **Framework**: Next.js 14+ with App Router
- **Styling**: Tailwind CSS with custom components
- **AI Integration**: OpenAI GPT-4 for planning and synthesis
- **Search API**: Tavily for web search capabilities
- **State Management**: React hooks for component state
- **TypeScript**: Full type safety throughout the application

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Tavily API key
- OpenAI API key

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd research-ai-agent
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp env.example .env.local
```

Edit `.env.local` and add your API keys:
```
TAVILY_API_KEY=your_tavily_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
```

### Getting API Keys

#### Tavily API Key
1. Visit [Tavily](https://tavily.com/)
2. Sign up for an account
3. Get your API key from the dashboard

#### OpenAI API Key
1. Visit [OpenAI Platform](https://platform.openai.com/)
2. Create an account or sign in
3. Navigate to API Keys section
4. Create a new API key

### Running the Application

1. Start the development server:
```bash
npm run dev
```

2. Open [http://localhost:3000](http://localhost:3000) in your browser

## Usage

### Starting a Research Mission

1. Enter your research mission in the input field
2. Click "Start Research Mission"
3. Watch as the AI agent:
   - Breaks down your mission into logical steps
   - Executes web searches for each step
   - Synthesizes findings into coherent insights
   - Generates a comprehensive final report

### Example Missions

- "Research the current state of renewable energy adoption in Europe"
- "Analyze competitor pricing strategies in the SaaS market"
- "Investigate recent developments in quantum computing applications"

### Understanding the Results

The application provides:
- **Progress Tracking**: Real-time updates on research progress
- **Step Details**: Expandable sections showing research findings and sources
- **Final Report**: Comprehensive analysis with executive summary
- **Source References**: All sources used with proper citations
- **Export Options**: Download or copy the complete research report

## Project Structure

```
├── app/
│   ├── api/research/route.ts    # API endpoint for research operations
│   ├── globals.css              # Global styles and Tailwind imports
│   ├── layout.tsx               # Root layout component
│   └── page.tsx                 # Main application page
├── components/
│   ├── MissionInput.tsx         # Mission input interface
│   ├── ProgressTracker.tsx      # Research progress display
│   ├── StepDisplay.tsx          # Individual step details
│   └── ResultsDisplay.tsx       # Final results presentation
├── lib/
│   ├── ai-client.ts            # OpenAI integration
│   ├── research-agent.ts       # Main research orchestration
│   └── tavily-client.ts        # Tavily search integration
└── ...config files
```

## API Integration

### Tavily Search API
- Provides web search capabilities
- Returns structured search results with content snippets
- Handles query optimization and result deduplication

### OpenAI API
- Generates research plans from mission descriptions
- Synthesizes search results into coherent findings
- Creates comprehensive final reports

## Customization

### Adding New Research Types
Modify the AI prompts in `lib/ai-client.ts` to support different research methodologies or output formats.

### Styling Changes
Update `app/globals.css` and component files to customize the appearance and user experience.

### API Configuration
Adjust search parameters and AI model settings in the respective client files.

## Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms
The application can be deployed to any platform that supports Next.js applications. Ensure environment variables are properly configured.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues and questions:
1. Check the GitHub issues page
2. Review the documentation
3. Create a new issue with detailed information

## Roadmap

- [ ] Support for additional AI providers
- [ ] Enhanced export formats (PDF, Word)
- [ ] Research mission templates
- [ ] Collaborative research features
- [ ] Advanced search filters
- [ ] Research history and saved missions
