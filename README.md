# AI-Powered Support Ticket Triage System

A full-stack web application that analyzes support tickets using local heuristic-based AI logic, persists data in PostgreSQL, and provides a clean React frontend for ticket submission and management.

## Features

- **REST API**: POST `/api/tickets/analyze` for ticket analysis, GET `/api/tickets` for ticket listing
- **AI Analysis**: Local keyword-based classification with configurable rules
- **Database**: PostgreSQL with Drizzle ORM for data persistence
- **Frontend**: React with Tailwind CSS for responsive UI
- **Docker**: Containerized deployment with docker-compose
- **Testing**: Unit tests with Vitest
- **Validation**: Input validation with Zod

## Architecture

### Backend
- **Framework**: Next.js 16 with App Router
- **Database**: PostgreSQL with Drizzle ORM
- **Validation**: Zod schemas
- **AI Logic**: Config-driven keyword matching in `lib/analyzer.ts`

### Frontend
- **Framework**: React 19 with TypeScript
- **Styling**: Tailwind CSS
- **State**: React hooks for local state management

### AI/NLP Logic
- **Classification**: Keyword-based categorization into Billing, Technical, Account, Feature Request, Other
- **Priority**: P0-P3 based on severity signals
- **Urgency**: Boolean detection of urgent keywords
- **Confidence**: Score based on keyword match density
- **Custom Rule**: Special handling for security-related tickets

## Setup & Installation

### Prerequisites
- Node.js 20+
- Docker and Docker Compose
- PostgreSQL (or use Docker)

### Local Development

1. **Clone and install dependencies:**
   ```bash
   git clone <repository-url>
   cd ai-ticket-triage
   npm install
   ```

2. **Database Setup:**
   ```bash
   # For local PostgreSQL
   createdb ticket_triage
   # Or use the provided Neon database URL in .env
   ```

3. **Run database migrations:**
   ```bash
   npx drizzle-kit push
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

5. **Run tests:**
   ```bash
   npm test
   ```

### Docker Deployment

1. **Build and run with Docker Compose:**
   ```bash
   docker-compose up --build
   ```

2. **Access the application:**
   - Frontend: http://localhost:3000
   - Database: localhost:5432 (if exposed)

## API Endpoints

### POST /api/tickets/analyze
Analyzes a support ticket message.

**Request Body:**
```json
{
  "message": "My billing system is down urgently"
}
```

**Response:**
```json
{
  "id": 1,
  "message": "My billing system is down urgently",
  "category": "Billing",
  "priority": "P0",
  "urgency": true,
  "confidence": 0.85,
  "keywords": "billing, system, down",
  "signals": "urgent, down, billing",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

### GET /api/tickets
Returns list of analyzed tickets (latest first).

**Response:**
```json
[
  {
    "id": 1,
    "message": "My billing system is down urgently",
    "category": "Billing",
    "priority": "P0",
    "urgency": true,
    "confidence": 0.85,
    "keywords": "billing, system, down",
    "signals": "urgent, down, billing",
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
]
```

## Configuration

### Classification Rules
Located in `config/rule.ts`:

- **CATEGORY_RULES**: Maps categories to keyword arrays
- **URGENCY_KEYWORDS**: Words that trigger urgency detection
- **PRIORITY_SIGNALS**: Maps priority levels to severity keywords

### Custom Rule
The analyzer includes a special rule for security-related tickets:
- Any message containing "security" gets P0 priority, Technical category, and 98% confidence
- This demonstrates domain-specific customization

## Testing

Run the test suite:
```bash
npm test          # Watch mode
npm run test:run  # Single run
```

Tests cover:
- Category classification accuracy
- Priority assignment logic
- Urgency detection
- Custom security rule
- Confidence scoring
- Keyword and signal extraction

## Design Decisions & Trade-offs

### Data Model
**Decision**: Used PostgreSQL with a single `tickets` table containing all analysis results.

**Rationale**: Simple schema that captures all required fields. Used `text` for keywords/signals as comma-separated strings for easy storage and retrieval.

**Trade-offs**:
- Normalized design would require additional tables for keywords/signals
- Chose denormalized approach for simplicity and performance
- Could be optimized with JSON columns in PostgreSQL if needed

### API Structure
**Decision**: RESTful endpoints with Next.js API routes.

**Rationale**: Simple, familiar structure. Single responsibility per endpoint.

**Trade-offs**:
- Could use GraphQL for more flexible queries
- Chose REST for simplicity and assignment requirements

### Classification Approach
**Decision**: Keyword-based matching with configurable rules.

**Rationale**: No external AI APIs required, fast execution, easily maintainable.

**Trade-offs**:
- Limited accuracy compared to ML models
- Requires manual rule maintenance
- Cannot handle context or synonyms well

### Frontend Architecture
**Decision**: Single-page React application with hooks.

**Rationale**: Simple state management, responsive design.

**Trade-offs**:
- No global state management (Redux/Zustand) - not needed for this scope
- Could benefit from more advanced patterns for larger applications

## Limitations & Future Improvements

### Current Limitations
1. **AI Logic**: Simple keyword matching misses context and synonyms
2. **Scalability**: Single database table may need partitioning for high volume
3. **Error Handling**: Basic error responses, could be more detailed
4. **Security**: No authentication or rate limiting
5. **Performance**: No caching or optimization for high traffic

### Potential Improvements
1. **Enhanced AI**: Integrate with local ML models or more sophisticated NLP
2. **Real-time Updates**: WebSocket support for live ticket updates
3. **Advanced Search**: Full-text search with PostgreSQL
4. **Analytics Dashboard**: Charts and metrics for ticket trends
5. **Multi-tenancy**: Support for multiple organizations
6. **API Versioning**: Versioned endpoints for backward compatibility
7. **Monitoring**: Logging and metrics collection

## Customization: Security Priority Rule

### Rationale
Added a custom classification rule that automatically assigns P0 (critical) priority to any ticket containing the word "security". This ensures that security-related issues receive immediate attention, which is crucial for maintaining system integrity and user trust.

### Implementation
```typescript
if (text.includes("security")) {
  return {
    category: "Technical",
    priority: "P0",
    urgency: true,
    confidence: 0.98,
    keywords: ["security"],
    signals: ["custom_security_rule"],
  };
}
```

### Why This Rule?
- **Business Impact**: Security issues can have severe consequences
- **Regulatory Compliance**: Many industries require immediate security response
- **Risk Mitigation**: Prevents escalation of security vulnerabilities
- **User Safety**: Protects user data and system integrity

### Demo
Try submitting: "There is a security vulnerability in the login system"
- Expected: P0 priority, Technical category, 98% confidence

## Deployment

### Docker Build
```bash
# Build the image
docker build -t ticket-triage .

# Run with docker-compose
docker-compose up -d
```

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `NODE_ENV`: Environment (development/production)

## Contributing

1. Follow existing code style and patterns
2. Add tests for new features
3. Update documentation
4. Ensure Docker builds work

## License

MIT License
