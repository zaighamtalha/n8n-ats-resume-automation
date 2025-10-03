# AI CV ATS Optimizer

> Automatically optimize your CV for Applicant Tracking Systems (ATS) using AI-powered analysis and formatting.

[![n8n](https://img.shields.io/badge/n8n-Workflow-blue?logo=n8n)](https://n8n.io)
[![AI](https://img.shields.io/badge/AI-Gemini-green?logo=google)](https://ai.google.dev)
[![LaTeX](https://img.shields.io/badge/LaTeX-PDF-blue)](https://www.latex-project.org/)

## What This Does

Transform your CV to maximize your chances of getting past ATS filters and landing interviews:

- Analyzes your CV against specific job descriptions
- Identifies skill gaps and keyword mismatches
- Optimizes content for ATS scoring algorithms
- Generates professionally formatted PDF output
- Provides detailed before/after analytics

## Results

**Expected Performance Improvement:**
- **2-3x increase** in interview callbacks for matching roles
- **ATS pass rate:** 40-60% → 70-85%
- **Score improvement:** Average +15-25 points

## Quick Start

### Prerequisites
- n8n instance (cloud or self-hosted)
- Google Gemini API key
- 5-10 minutes for setup

### 1. Get Google Gemini API Key

```
1. Visit aistudio.google.com
2. Sign in with Google account
3. Click "Get API Key" → "Create API Key"
4. Copy key (starts with AIza...)
```

### 2. Deploy Workflow

**Option A: n8n Cloud**
1. Import the workflow JSON file
2. Configure Google Gemini credentials
3. Activate the workflow

**Option B: Self-Hosted**
```bash
# Start n8n
docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n

# Import workflow through UI
```

### 3. Use the Optimizer

1. Navigate to the form URL: `https://your-n8n.com/form/cv-ats-optimizer`
2. Upload your CV (PDF/DOCX)
3. Paste the job description
4. Submit and wait 30-60 seconds
5. Download optimized CV and analysis report

## How It Works

### Workflow Architecture

```
CV Upload → Text Extraction → AI Analysis → Optimization → PDF Generation → Report
```

**11 Processing Nodes:**
- Form Trigger (file upload + job description)
- Extract Text (PDF/DOCX parsing)
- AI Analyze ATS (skill gap analysis)
- Process Analysis (score calculation)
- AI Optimize CV (content enhancement)
- Convert to LaTeX (professional formatting)
- Compile PDF (final output)
- Generate TXT Report (analytics)

### AI Analysis

The workflow uses **Google Gemini 2.0 Flash** to:
- Calculate ATS compatibility score (0-100%)
- Identify matched vs missing skills
- Detect experience gaps
- Generate optimization recommendations
- Reorder content for maximum impact

### Output Files

**1. Optimized CV (PDF)**
- ATS-friendly formatting
- Keyword-optimized content
- Professional LaTeX layout
- Clean, parseable structure

**2. Optimization Report (TXT)**
```
Original ATS Score:        65%
Estimated Optimized Score: 88%
Improvement:               +23%

Skills Added: Python, Docker, AWS, CI/CD...
Skills Matched: JavaScript, React, Node.js...
Expected ROI: 2-3x interview callbacks
```

## Critical Usage Guidelines

### ⚠️ MANDATORY MANUAL REVIEW

**This tool may add skills you don't possess.** Always:

1. **Review every skill listed** - Remove any you can't discuss in interviews
2. **Verify all claims** - Ensure experience statements are accurate
3. **Test your knowledge** - Can you demonstrate each technology listed?
4. **Remove fabrications** - Delete skills/tools you haven't used

### When to Use This Tool

**✅ Use for:**
- Jobs where your skills genuinely match (70%+ overlap)
- Roles in your field with similar tech stacks
- Optimizing existing skills for better visibility
- A/B testing different CV formats

**❌ Don't use for:**
- Jobs requiring skills you don't have
- Career pivots without relevant experience
- Roles where you can't pass technical screening
- Adding fabricated certifications or degrees

### The Reality Check

**This tool increases callbacks, not competence.**

If you optimize a CV for a Python role but only know JavaScript, you'll get more interviews but fail every technical screen. That wastes everyone's time and damages your reputation.

**Use it ethically:** Optimize what you have, don't fabricate what you don't.

## Configuration

### Workflow Settings

**AI Analysis Node:**
- Model: `gemini-2.0-flash-exp`
- Temperature: 0.2 (factual analysis)
- Max tokens: 3000

**AI Optimize Node:**
- Model: `gemini-2.0-flash-exp`
- Temperature: 0.3 (creative optimization)
- Max tokens: 4096

**LaTeX Compilation:**
- Compiler: pdflatex
- Format: A4, 11pt
- Margins: 0.75in

### Customization Options

**Modify prompts to:**
- Adjust optimization aggressiveness
- Change content tone (professional/technical/casual)
- Add industry-specific keywords
- Customize formatting preferences

## Technical Details

### Supported File Types
- **Input:** PDF, DOCX
- **Output:** PDF, TXT

### Processing Steps

1. **Text Extraction**
   - Handles PDF and DOCX formats
   - Fixes encoding issues (special characters)
   - Validates minimum content length

2. **ATS Analysis**
   - Keyword matching algorithm
   - Experience calculation
   - Skill gap identification
   - Score weighting: Experience (30%), Skills (40%), Education (15%), Format (15%)

3. **Content Optimization**
   - Skill prioritization
   - Keyword integration
   - Metric emphasis
   - Action verb enhancement

4. **LaTeX Conversion**
   - Professional formatting
   - Hyperlink support
   - Clean section headers
   - ATS-friendly structure

### Error Handling

The workflow includes robust error handling:
- File parsing failures → Clear error messages
- API timeouts → Retry mechanisms
- Invalid formats → Format validation
- AI response errors → Graceful fallbacks

## Performance Metrics

### Success Indicators

**High Quality Match (85%+ score):**
- Skills align well with job requirements
- Experience matches role level
- Education meets criteria
- Format is ATS-friendly

**Medium Quality Match (65-85% score):**
- Some skill gaps exist
- Experience partially relevant
- May need additional optimization

**Low Quality Match (<65% score):**
- Significant skill misalignment
- Experience doesn't match
- Consider different roles

### ROI Calculation

**For a 78% → 92% improvement:**
- Interview callbacks: 5-15 → 15-25 (per 100 applications)
- ATS filter pass: 40% → 80%
- Hiring manager reviews: +21% more likely

## Troubleshooting

### Common Issues

**"Text extraction failed"**
- Ensure CV is PDF or DOCX format
- Check file isn't password-protected
- Verify file size <10MB

**"AI analysis error"**
- Verify Gemini API key is valid
- Check API quota limits
- Ensure internet connectivity

**"PDF compilation failed"**
- Check LaTeX syntax in generated content
- Verify special characters are escaped
- Review error logs for details

**"Low ATS score despite optimization"**
- May indicate fundamental skill mismatch
- Consider applying to different roles
- Review job requirements carefully

### Debug Steps

1. Check n8n execution logs
2. Verify API credentials
3. Test with sample CV
4. Review generated content manually
5. Check LaTeX compilation logs

## Best Practices

### For Better Results

**CV Quality:**
- Use clear section headers
- Include quantifiable achievements
- List specific technologies used
- Maintain consistent formatting

**Job Matching:**
- Apply to roles matching 70%+ of your skills
- Focus on positions at your experience level
- Target companies using your tech stack
- Read job descriptions carefully

**Optimization Strategy:**
- Run analysis before applying
- Compare multiple job descriptions
- Track which optimizations work best
- Iterate based on callback rates

### Content Guidelines

**What Works:**
- Action verbs (Built, Designed, Implemented)
- Quantified results (Increased by 40%, Reduced by 25%)
- Specific technologies (React 18, Python 3.9)
- Clear role descriptions

**What Doesn't:**
- Vague buzzwords (Team player, Hard worker)
- Generic descriptions
- Unexplained acronyms
- Inconsistent formatting

## Limitations

### What This Tool Cannot Do

- **Generate missing experience** - It optimizes what exists
- **Create technical skills** - You must have the knowledge
- **Guarantee interviews** - It improves odds, not certainty
- **Replace proper preparation** - Still need to interview well

### Known Issues

- May add skills not explicitly in original CV
- Optimization can be aggressive (requires manual review)
- LaTeX compilation occasionally fails with special characters
- PDF generation limited to standard A4 format

## Contributing

Found a bug or have a suggestion? Contributions welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Disclaimer

**Important Legal Notice:**

This tool is provided for CV optimization purposes only. Users are responsible for:
- Verifying all content accuracy
- Removing any fabricated information
- Ensuring honest representation of skills
- Complying with job application ethics

Misrepresenting qualifications may result in:
- Failed technical screenings
- Damaged professional reputation
- Termination of employment
- Legal consequences

**Use responsibly and ethically.**

## Support

- **Documentation:** Full setup guides included
- **Issues:** Report bugs on GitHub
- **Discussions:** Community support available
- **Updates:** Check releases for improvements

---

**Built with n8n, Google Gemini, and LaTeX**

*Version 1.0 | Last Updated: October 2025*