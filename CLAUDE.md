# YouTube Automation with CrewAI - Project Documentation

## Project Overview

This project automates the YouTube video preparation workflow using CrewAI, an AI agent orchestration framework. It leverages multiple specialized AI agents to conduct competitive research, generate optimized titles, create compelling descriptions, and draft promotional emails for YouTube videos.

**Primary Goal:** Streamline the pre-production process for YouTube content creators by automating research, title ideation, description writing, and email marketing tasks.

**Technology Stack:**
- **Framework:** CrewAI v0.19.0+ with hierarchical process support
- **LLM:** OpenAI GPT-4
- **APIs:** YouTube Data API v3
- **Language:** Python 3.10-3.11
- **Dependency Management:** Poetry

## Project Structure

```
automate-youtube-with-crewai/
├── agents.py                    # AI agent definitions
├── tasks.py                     # Task definitions and workflows
├── main.py                      # Main execution script
├── tools/                       # Custom CrewAI tools
│   ├── __init__.py
│   ├── youtube_video_search_tool.py      # YouTube search functionality
│   └── youtube_video_details_tool.py     # Video details retrieval
├── output/                      # Generated reports (gitignored)
├── .env.example                 # Environment variables template
├── pyproject.toml              # Project dependencies
└── README.md                   # Basic project info (needs update)
```

## AI Agents

The system employs 5 specialized agents working in a hierarchical structure:

### 1. YouTube Manager (agents.py:10-26)
**Role:** Project overseer and coordinator
**Responsibilities:**
- Orchestrates the entire video preparation workflow
- Delegates tasks to specialized agents
- Ensures all deliverables are completed
- Follows a systematic 4-step process for video success

### 2. Research Manager (agents.py:28-40)
**Role:** Competitive research coordinator
**Responsibilities:**
- Finds 15+ high-performing videos on the same topic
- Analyzes competitor titles, descriptions, and performance metrics
- Populates research database for other agents
**Tools:** YouTube Video Search Tool, YouTube Video Details Tool

### 3. Title Creator (agents.py:42-51)
**Role:** Title optimization specialist
**Responsibilities:**
- Generates 10 potential video titles
- Ensures titles are under 70 characters
- Optimizes for high click-through rate (CTR)
- Uses competitive research data

### 4. Description Creator (agents.py:53-60)
**Role:** Video description writer
**Responsibilities:**
- Creates compelling video descriptions
- Incorporates links, resources, and timestamps placeholders
- Follows established formatting standards

### 5. Email Creator (agents.py:62-74)
**Role:** Email marketing specialist
**Responsibilities:**
- Drafts promotional emails for subscriber lists
- Matches creator's voice and tone
- Includes human review workflow for final approval
**Tools:** Human feedback tool

## Custom Tools

### YouTube Video Search Tool (tools/youtube_video_search_tool.py)
**Purpose:** Search YouTube for videos by keyword
**Input:**
- `keyword`: Search term
- `max_results`: Number of results (default: 10)

**Output:** List of VideoSearchResult objects containing:
- Video ID
- Title
- Channel ID and title
- Days since published

**API Usage:** YouTube Data API v3 search endpoint

### YouTube Video Details Tool (tools/youtube_video_details_tool.py)
**Purpose:** Retrieve detailed statistics for specific videos
**Input:**
- `video_id`: YouTube video identifier

**Output:** VideoDetails object containing:
- Title
- View count
- Like/dislike counts
- Comment count
- Channel subscriber count

**API Usage:** YouTube Data API v3 videos and channels endpoints

## Core Workflows

### Main Workflow (Hierarchical Process)

The system executes three primary tasks in hierarchical order:

1. **manage_youtube_video_creation** (tasks.py:8-104)
   - Oversees entire preparation process
   - Outputs: Comprehensive report with research table, titles, description, and email
   - Output file: `output/YouTube_Video_Creation_Report.txt`

2. **manage_youtube_video_research** (tasks.py:106-142)
   - Researches 15 high-performing competitor videos
   - Outputs: CSV-formatted research data with semicolon delimiters
   - Critical fields: Title, view count, days published, subscriber count, video URL

3. **create_email_announcement_for_new_video** (tasks.py:194-281)
   - Creates promotional email draft
   - Requires human review before finalization
   - Matches creator's established voice and tone

### Additional Task Definitions

The codebase includes additional task definitions for:
- **create_youtube_video_title** (tasks.py:144-162): Generate 10 title variations
- **create_youtube_video_description** (tasks.py:164-192): Create video description

**Note:** These tasks are defined but not currently active in the main crew execution (main.py:71-81).

## Configuration

### Environment Variables (.env.example)
```bash
YOUTUBE_API_KEY=your_youtube_api_key
OPENAI_API_KEY=your_openai_api_key
```

### Current Video Configuration (main.py:32-41)
The system is currently configured for a video about:
- **Topic:** "Automating Tasks Using CrewAI"
- **Focus:** Using CrewAI for YouTube automation, new features, custom tools

## Development History

### Evolution (Git Commits)

1. **v1 Foundation** (commit: 11935b8)
   - Initial working implementation
   - Basic agent and task structure

2. **Refactoring** (commit: 32dbf42)
   - Cleaned up __pycache__ files
   - Improved code organization

3. **Task Integration** (commit: 2ee334e)
   - Attempted to merge YouTube tasks
   - Note: "very close to working"
   - Indicates some coordination challenges

4. **Cleanup & Improvements** (commit: 421418f)
   - Code quality improvements
   - Refactoring of tools into separate files
   - Removed monolithic youtube_tools.py
   - Added individual tool files

5. **Issue Resolution** (commit: 0f46a5c - HEAD)
   - Fixed remaining issues
   - Updated dependencies
   - Refined task descriptions

### Key Refactorings

**Tool Architecture:**
- **Before:** Single `tools/youtube_tools.py` file
- **After:** Separated into `youtube_video_search_tool.py` and `youtube_video_details_tool.py`
- **Benefit:** Better modularity, clearer responsibilities

**Task Structure:**
- Significant rewrites to task descriptions and expected outputs
- Better alignment with CrewAI v0.19.0+ features
- Enhanced expected_output specifications

## What's Working

✅ **Custom YouTube API Integration**
- Both search and details tools functional
- Proper error handling with `raise_for_status()`
- Clean data models using Pydantic

✅ **Agent Architecture**
- Well-defined roles and responsibilities
- Clear delegation hierarchy
- Appropriate tool assignments

✅ **Task Definitions**
- Comprehensive task descriptions
- Detailed expected output formats
- Example-driven specifications

✅ **Hierarchical Process**
- GPT-4 as manager LLM
- Proper agent coordination structure
- Sequential task execution

## Known Issues & Challenges

### 1. Task Coordination (Partially Resolved)
**Issue:** Commit message "Need to merge Youtube tasks together"
**Status:** Addressed in subsequent commits but may need testing
**Impact:** Some tasks may not properly share data between agents

### 2. Output File Generation
**Issue:** No `output/` directory exists (gitignored)
**Status:** Directory needs to be created on first run
**Solution:** Add directory creation in main.py or document manual creation

### 3. Data Persistence
**Issue:** From README TODO - "Save data locally in a way where it doesn't overwrite data"
**Status:** Not implemented
**Impact:** Each run may overwrite previous research and outputs

### 4. Documentation Gap
**Issue:** README.md only contains TODOs, not actual documentation
**Status:** Needs comprehensive update
**Impact:** New users lack onboarding information

### 5. Title Variation Feature
**Issue:** From README TODO - "Come up with potential titles & have it riff off those"
**Status:** Title creator exists but may not iterate/riff on variations
**Impact:** May not explore full creative space for titles

## What's Next - Recommended Roadmap

### Immediate Priorities

1. **Testing & Validation**
   - Run full workflow end-to-end
   - Validate YouTube API integration
   - Verify output file generation
   - Test hierarchical process execution

2. **Output Management**
   - Create output directory automatically
   - Implement timestamped file naming
   - Add data persistence without overwriting

3. **Documentation**
   - Update README.md with:
     - Setup instructions
     - API key configuration
     - Usage examples
     - Expected outputs
   - Add inline code comments
   - Create usage examples

### Short-term Enhancements

4. **Title Iteration Feature**
   - Implement title variation generator
   - Add feedback loop for title refinement
   - Test different title styles/formats

5. **Error Handling**
   - Add try-catch blocks for API failures
   - Handle rate limiting gracefully
   - Validate API keys on startup

6. **Configuration Flexibility**
   - Move video_topic and video_details to config file or CLI args
   - Support multiple video configurations
   - Add template system for different video types

### Long-term Improvements

7. **Data Analytics**
   - Store historical research data
   - Analyze patterns in successful titles
   - Build performance prediction models

8. **Extended Features**
   - Thumbnail suggestion system
   - Tag/keyword recommendations
   - Optimal posting time analysis
   - Competitor trend tracking

9. **Integration Enhancements**
   - Direct YouTube upload integration
   - Email service provider integration (SendGrid, Mailchimp)
   - Analytics dashboard
   - Webhook support for automation triggers

10. **Testing & Quality**
    - Unit tests for custom tools
    - Integration tests for workflows
    - Mock API responses for testing
    - Performance benchmarking

## Usage Instructions

### Setup

1. **Install Dependencies:**
   ```bash
   poetry install
   ```

2. **Configure Environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

3. **Get API Keys:**
   - **YouTube Data API:** https://console.cloud.google.com/
   - **OpenAI API:** https://platform.openai.com/

### Running the System

```bash
poetry run python main.py
```

### Expected Output

The system generates a comprehensive report at `output/YouTube_Video_Creation_Report.txt` containing:

1. **Research Table:** 15 competitor videos with metrics
2. **Title Suggestions:** 10 optimized titles (<70 characters)
3. **Video Description:** Formatted with links and placeholders
4. **Email Draft:** Promotional email for subscribers

### Customization

Edit `main.py` lines 32-41 to change:
- `video_topic`: The subject of your video
- `video_details`: Detailed description of video content

## Technical Notes

### CrewAI Configuration

**Process Type:** Hierarchical
- Requires manager_llm parameter
- Agents must allow_delegation=True
- Manager coordinates task execution

**Agent Tools:**
- Research Manager: YouTube search and details tools
- Email Creator: Human feedback tool
- Other agents: No specific tools (rely on LLM capabilities)

### API Considerations

**YouTube API Quotas:**
- Search: 100 quota units per request
- Video details: 1 quota unit per request
- Default daily quota: 10,000 units
- Each workflow run: ~115 units (1 search + 15 details requests)

**Cost Optimization:**
- Consider caching search results
- Implement request batching
- Monitor quota usage

### Python Version Requirements

**Supported:** Python 3.10.0 - 3.11.x
**Not Supported:** Python 3.12+ (CrewAI compatibility issue)

## Resources & References

**CrewAI Documentation:**
- Official Docs: https://www.crewai.io/
- Examples: https://github.com/joaomdmoura/crewAI-examples/

**YouTube API:**
- Documentation: https://developers.google.com/youtube/v3
- Python Client: https://github.com/googleapis/google-api-python-client

**Related Projects:**
- Original tutorial by Brandon Hancock
- LinkedIn: https://www.linkedin.com/in/brandon-hancock-ai/

## Contributing

When contributing to this project:

1. Test all YouTube API integrations
2. Ensure agents properly delegate tasks
3. Validate output file generation
4. Update this documentation with changes
5. Follow existing code style (Ruff configuration in pyproject.toml)

## License & Credits

**Authors:**
- Brandon Hancock (bhancock_ai) - brandon@brandonhancock.io
- João Moura - joaomdmoura@gmail.com

**Framework:** CrewAI by João Moura

---

**Last Updated:** 2025-11-16
**Project Version:** 0.1.0
**Status:** Development (v1 complete, testing in progress)
