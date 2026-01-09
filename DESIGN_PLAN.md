# Daily Reflections iOS App - Design Plan

## Executive Summary

The Daily Reflections app is a minimalist iOS application designed to help users maintain consistent journaling habits through structured, template-based reflections. The app emphasizes flexibility (customizable card-based templates), continuity (easy access to previous reflections), and long-term value (powerful search and export capabilities).

## Core Design Philosophy

1. **Composability**: Templates are built from reusable cards, allowing users to create personalized reflection structures
2. **Temporal Organization**: Five reflection types (daily, weekly, monthly, quarterly, yearly) provide natural rhythm
3. **Contextual Continuity**: Easy access to previous similar reflections maintains consistency
4. **Minimalist UI**: Clean, modern interface that doesn't distract from the reflection process
5. **Data Ownership**: Full export capabilities ensure users own their reflection data

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
│  │  Home View │  │ Editor View│  │Search View │        │
│  └────────────┘  └────────────┘  └────────────┘        │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                   Business Logic Layer                   │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
│  │ Template   │  │ Reflection │  │   Export   │        │
│  │ Manager    │  │  Manager   │  │  Manager   │        │
│  └────────────┘  └────────────┘  └────────────┘        │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                    Data Layer                            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
│  │  SwiftData │  │   Search   │  │ File Export│        │
│  │   Store    │  │   Index    │  │  Service   │        │
│  └────────────┘  └────────────┘  └────────────┘        │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

- **Platform**: iOS 17+ (SwiftUI + SwiftData)
- **Language**: Swift 5.9+
- **UI Framework**: SwiftUI with modern iOS design patterns
- **Data Persistence**: SwiftData (Apple's new persistence framework)
- **Search**: Built-in full-text search with SwiftData queries
- **Export**: FileManager + ZipFoundation for markdown export
- **Architecture Pattern**: MVVM (Model-View-ViewModel)

## Core Modules

### 1. Card System Module

**Purpose**: Foundation for building customizable reflection templates

**Components**:
- `Card` (Model): Represents a single content block
  - ID, title, content type (text, bullet list, numbered list, etc.)
  - Prompt text (the question/guidance shown to user)
  - Placeholder text
  - Display order

- `CardLibrary` (Manager): Manages the collection of reusable cards
  - CRUD operations for cards
  - Default card templates (gratitude, goals, challenges, wins, etc.)
  - Custom card creation

**Key Features**:
- Cards are reusable building blocks
- Each card has a type (free text, bullet points, checklist, etc.)
- Cards can be duplicated and modified
- Rich text editing support

### 2. Template System Module

**Purpose**: Combine cards into structured reflection templates

**Components**:
- `Template` (Model): A collection of cards in specific order
  - ID, name, type (daily/weekly/monthly/quarterly/yearly)
  - Ordered array of card references
  - Creation/modification dates

- `TemplateManager` (Manager): Manages template lifecycle
  - Create/edit/delete templates
  - Duplicate templates
  - Default templates for each reflection type
  - Template validation

**Key Features**:
- Drag-and-drop card ordering
- Multiple templates per reflection type
- Active template selection per type
- Template preview mode

### 3. Reflection Module

**Purpose**: Core reflection writing and storage

**Components**:
- `Reflection` (Model): A completed reflection entry
  - ID, date, type (daily/weekly/monthly/quarterly/yearly)
  - Template reference
  - Array of card responses (card ID + user content)
  - Metadata (creation date, last modified, word count)
  - Tags for categorization

- `ReflectionManager` (Manager): Handles reflection operations
  - Create new reflection
  - Save/update reflection
  - Retrieve reflections by type and date
  - Fetch "previous similar" reflection
  - Auto-save functionality

**Key Features**:
- Autosave every 30 seconds
- Draft state for incomplete reflections
- Rich text storage for each card response
- Timestamp tracking for analytics

### 4. Previous Reflection Viewer Module

**Purpose**: Show last similar reflection while writing

**Components**:
- `PreviousReflectionView`: Side-by-side or modal view
  - Shows previous reflection of same type
  - Navigation between multiple previous entries
  - Collapsible/expandable interface
  - Quick copy functionality

- `ReflectionNavigator` (Service): Logic for finding relevant previous entries
  - Get last daily/weekly/monthly/quarterly/yearly
  - Navigate chronologically backward
  - Smart suggestions based on date proximity

**Key Features**:
- Slide-over drawer on iPad
- Modal bottom sheet on iPhone
- Swipe gestures to navigate previous entries
- Highlight similar cards between current and previous

### 5. Search & Discovery Module

**Purpose**: Find reflections quickly using keywords and filters

**Components**:
- `SearchManager` (Service): Full-text search implementation
  - Search across all reflection content
  - Filter by reflection type
  - Date range filtering
  - Tag-based filtering

- `SearchIndexer` (Service): Maintains searchable index
  - Index reflection content on save
  - Update index on edit
  - Optimized query performance

**Key Features**:
- Real-time search as you type
- Search suggestions
- Recent searches history
- Advanced filters (type, date, tags)
- Highlight search terms in results

### 6. Export Module

**Purpose**: Export reflections as markdown files

**Components**:
- `ExportManager` (Service): Handles export operations
  - Generate markdown files (one per reflection)
  - Create ZIP archive
  - File naming conventions (YYYY-MM-DD-type.md)
  - Progress tracking for large exports

- `MarkdownFormatter` (Utility): Converts reflections to markdown
  - Template name as heading
  - Each card as section
  - Proper formatting for lists and text
  - Metadata footer

**Key Features**:
- Export all or filtered reflections
- Standard markdown format
- Maintains folder structure (by year/month)
- Share sheet integration
- Export to Files app or cloud services

### 7. UI/UX Module

**Purpose**: Clean, minimalist interface

**Components**:
- `HomeView`: Main dashboard
  - Quick access to create reflection (5 types)
  - Recent reflections grid/list
  - Streak counter and statistics
  - Search bar

- `EditorView`: Reflection writing interface
  - Card-based vertical layout
  - Previous reflection access button
  - Progress indicator
  - Auto-save status

- `TemplateBuilderView`: Template creation interface
  - Card library browser
  - Drag-and-drop template builder
  - Template preview
  - Card editor

- `LibraryView`: Browse cards and templates
  - Tabs for cards and templates
  - Grid or list view
  - Quick actions (edit, duplicate, delete)

**Design Principles**:
- iOS native feel (SF Symbols, system fonts)
- Generous whitespace
- Card-based UI with subtle shadows
- Smooth animations and transitions
- Dark mode support
- Accessibility features (Dynamic Type, VoiceOver)

## Data Models

### Core Entities

```swift
// Card Model
@Model
class Card {
    @Attribute(.unique) var id: UUID
    var title: String
    var promptText: String
    var placeholderText: String
    var cardType: CardType // text, bulletList, numberedList, etc.
    var createdAt: Date
    var modifiedAt: Date

    enum CardType: String, Codable {
        case text, bulletList, numberedList, checklist
    }
}

// Template Model
@Model
class Template {
    @Attribute(.unique) var id: UUID
    var name: String
    var reflectionType: ReflectionType
    var cardReferences: [UUID] // Ordered array of card IDs
    var isActive: Bool
    var createdAt: Date
    var modifiedAt: Date
}

// Reflection Model
@Model
class Reflection {
    @Attribute(.unique) var id: UUID
    var date: Date
    var reflectionType: ReflectionType
    var templateId: UUID
    var cardResponses: [CardResponse] // Card ID + user content
    var tags: [String]
    var isDraft: Bool
    var wordCount: Int
    var createdAt: Date
    var modifiedAt: Date
}

// Supporting Types
enum ReflectionType: String, Codable {
    case daily, weekly, monthly, quarterly, yearly
}

struct CardResponse: Codable {
    var cardId: UUID
    var content: String
}
```

## User Experience Flow

### 1. First Launch
```
Launch App → Welcome Screen → Setup Default Cards & Templates → Home Screen
```

### 2. Creating a Reflection
```
Home Screen → Select Type (Daily/Weekly/etc.) →
Choose Template (or use active) → Editor View →
Fill Cards (with optional previous reflection viewing) →
Auto-save → Mark Complete → Return to Home
```

### 3. Customizing Templates
```
Home Screen → Library Tab → Templates →
Select Template or Create New → Template Builder →
Browse Card Library → Add Cards to Template →
Reorder Cards → Save Template
```

### 4. Creating Custom Cards
```
Library Tab → Cards → Create New Card →
Enter Title, Prompt, Placeholder →
Select Card Type → Save Card →
Card Available in Library
```

### 5. Searching Reflections
```
Home Screen → Search Bar → Enter Keywords →
View Results → Apply Filters (Type/Date) →
Select Reflection → View in Read Mode
```

### 6. Exporting Data
```
Settings → Export → Select Date Range/Type →
Generate Export → Progress Indicator →
Share Sheet → Save to Files/Share
```

## Implementation Phases

### Phase 1: Foundation (Week 1-2)
- Set up SwiftUI + SwiftData project structure
- Implement core data models (Card, Template, Reflection)
- Create basic CRUD operations for all models
- Set up navigation structure
- Implement basic home screen

### Phase 2: Card & Template System (Week 3-4)
- Build card library UI
- Implement template builder with drag-and-drop
- Create default cards and templates
- Add card type variations
- Template activation logic

### Phase 3: Reflection Editor (Week 5-6)
- Build main reflection editor interface
- Implement card-based vertical layout
- Add auto-save functionality
- Draft and complete state management
- Rich text editing for card responses

### Phase 4: Previous Reflection Viewer (Week 7)
- Implement previous reflection fetching logic
- Build side-by-side viewer UI (iPad)
- Build bottom sheet viewer (iPhone)
- Add navigation between previous entries
- Optimize performance

### Phase 5: Search & Discovery (Week 8-9)
- Implement full-text search with SwiftData
- Build search UI with filters
- Add search suggestions
- Create advanced filtering options
- Optimize search performance

### Phase 6: Export Functionality (Week 10)
- Implement markdown formatter
- Build ZIP archive creation
- Add progress tracking
- Integrate share sheet
- Test export with large datasets

### Phase 7: Polish & Testing (Week 11-12)
- Refine UI/UX based on testing
- Implement dark mode
- Add accessibility features
- Performance optimization
- Bug fixes and edge cases
- App icon and launch screen

### Phase 8: Advanced Features (Future)
- iCloud sync
- Widgets for quick reflection
- Statistics and insights dashboard
- Reminder notifications
- Photo attachments
- Voice-to-text input

## Key Technical Decisions

### Why SwiftData?
- Modern, Swift-native persistence
- Seamless SwiftUI integration
- Built-in iCloud sync support (future)
- Better performance than CoreData
- Cleaner, more maintainable code

### Why Card-Based Architecture?
- Maximum flexibility for users
- Encourages consistent structure
- Reduces decision fatigue
- Easy to implement CRUD operations
- Scalable for future features

### Why Markdown Export?
- Universal format
- Human-readable
- Compatible with many apps (Obsidian, Notion, etc.)
- Easy to parse and manipulate
- Future-proof

## Success Metrics

1. **User Engagement**: Daily active users, reflection completion rate
2. **Flexibility**: Average number of custom cards/templates per user
3. **Retention**: 7-day, 30-day, 90-day retention rates
4. **Performance**: App launch time < 2s, search results < 500ms
5. **Reliability**: Crash-free rate > 99.5%

## Risk Mitigation

1. **Data Loss**: Implement robust auto-save and local backup
2. **Performance**: Lazy loading, pagination, background processing
3. **Complexity**: Progressive disclosure, helpful onboarding
4. **User Adoption**: Clear value proposition, seamless UX
5. **Scalability**: Efficient data models, indexed search

## Conclusion

This design provides a solid foundation for building a powerful yet simple reflection app. The modular architecture allows for incremental development, while the card-based system provides the flexibility users need. The emphasis on data ownership (export) and continuity (previous reflections) differentiates this app from generic journaling apps.
