# Daily Reflections iOS App - Technical Specification

**Version**: 1.0
**Last Updated**: 2026-01-09
**Target Platform**: iOS 17.0+
**Language**: Swift 5.9+

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technical Architecture](#2-technical-architecture)
3. [Data Models & Schemas](#3-data-models--schemas)
4. [Module Specifications](#4-module-specifications)
5. [User Interface Specifications](#5-user-interface-specifications)
6. [API & Service Contracts](#6-api--service-contracts)
7. [File Structure](#7-file-structure)
8. [Implementation Guidelines](#8-implementation-guidelines)
9. [Testing Strategy](#9-testing-strategy)
10. [Performance Requirements](#10-performance-requirements)
11. [Security & Privacy](#11-security--privacy)
12. [Error Handling](#12-error-handling)
13. [Accessibility](#13-accessibility)

---

## 1. Project Overview

### 1.1 Purpose
Build an iOS application for structured daily reflections using a card-based template system with five reflection types (daily, weekly, monthly, quarterly, yearly).

### 1.2 Core Requirements
- ✅ Card-based template system (reusable, composable)
- ✅ Five reflection types with separate storage
- ✅ Previous reflection viewer during writing
- ✅ Full-text search with keyword filtering
- ✅ Markdown export with ZIP compression
- ✅ Minimalist, modern UI

### 1.3 Technology Stack
```yaml
Platform: iOS 17.0+
Language: Swift 5.9+
UI Framework: SwiftUI
Persistence: SwiftData
Architecture: MVVM
Minimum Device: iPhone SE (3rd gen), iPad Air (4th gen)
Dependencies:
  - ZipArchive (for export functionality)
  - SF Symbols 5
```

---

## 2. Technical Architecture

### 2.1 Architecture Pattern: MVVM

```
┌─────────────────────────────────────────────────────────────┐
│                          Views (SwiftUI)                     │
│  HomeView, EditorView, TemplateBuilderView, SearchView       │
└─────────────────────────────────────────────────────────────┘
                            ↕ Binding
┌─────────────────────────────────────────────────────────────┐
│                       ViewModels                             │
│  HomeViewModel, EditorViewModel, TemplateViewModel, etc.     │
└─────────────────────────────────────────────────────────────┘
                            ↕ Service Calls
┌─────────────────────────────────────────────────────────────┐
│                    Services/Managers                         │
│  ReflectionManager, TemplateManager, SearchManager, etc.     │
└─────────────────────────────────────────────────────────────┘
                            ↕ CRUD Operations
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│              SwiftData Models & ModelContainer               │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Dependency Injection
- Use environment objects for managers
- Protocol-based design for testability
- Repository pattern for data access

### 2.3 State Management
- SwiftUI @State for local view state
- @Observable macro for ViewModels (iOS 17+)
- Environment objects for shared state
- UserDefaults for app preferences

---

## 3. Data Models & Schemas

### 3.1 Card Model

**Purpose**: Represents a reusable content block for templates

```swift
import SwiftData
import Foundation

@Model
final class Card {
    // MARK: - Properties
    @Attribute(.unique) var id: UUID
    var title: String
    var promptText: String
    var placeholderText: String
    var cardType: CardType
    var createdAt: Date
    var modifiedAt: Date
    var isSystemCard: Bool // Default cards can't be deleted

    // MARK: - Enums
    enum CardType: String, Codable {
        case text           // Single/multi-line text
        case bulletList     // Bullet points
        case numberedList   // Numbered list
        case checklist      // Items with checkboxes

        var icon: String {
            switch self {
            case .text: return "text.alignleft"
            case .bulletList: return "list.bullet"
            case .numberedList: return "list.number"
            case .checklist: return "checklist"
            }
        }
    }

    // MARK: - Initializer
    init(
        id: UUID = UUID(),
        title: String,
        promptText: String,
        placeholderText: String = "",
        cardType: CardType = .text,
        isSystemCard: Bool = false
    ) {
        self.id = id
        self.title = title
        self.promptText = promptText
        self.placeholderText = placeholderText
        self.cardType = cardType
        self.createdAt = Date()
        self.modifiedAt = Date()
        self.isSystemCard = isSystemCard
    }
}

// MARK: - Validation
extension Card {
    var isValid: Bool {
        !title.trimmingCharacters(in: .whitespaces).isEmpty &&
        !promptText.trimmingCharacters(in: .whitespaces).isEmpty
    }
}
```

**Database Schema**:
```
Card Table:
- id: UUID (Primary Key, Unique)
- title: String (Indexed)
- promptText: String
- placeholderText: String
- cardType: String (Enum raw value)
- createdAt: Date
- modifiedAt: Date (Indexed)
- isSystemCard: Bool
```

### 3.2 Template Model

**Purpose**: Defines the structure of a reflection by ordering cards

```swift
import SwiftData
import Foundation

@Model
final class Template {
    // MARK: - Properties
    @Attribute(.unique) var id: UUID
    var name: String
    var reflectionType: ReflectionType
    var cardOrder: [UUID] // Ordered array of card IDs
    var isActive: Bool // One active template per reflection type
    var isSystemTemplate: Bool
    var createdAt: Date
    var modifiedAt: Date

    // MARK: - Enums
    enum ReflectionType: String, Codable, CaseIterable {
        case daily = "Daily"
        case weekly = "Weekly"
        case monthly = "Monthly"
        case quarterly = "Quarterly"
        case yearly = "Yearly"

        var icon: String {
            switch self {
            case .daily: return "sun.max.fill"
            case .weekly: return "calendar.day.timeline.left"
            case .monthly: return "calendar"
            case .quarterly: return "chart.bar.fill"
            case .yearly: return "star.fill"
            }
        }

        var color: String {
            switch self {
            case .daily: return "orange"
            case .weekly: return "blue"
            case .monthly: return "purple"
            case .quarterly: return "green"
            case .yearly: return "pink"
            }
        }
    }

    // MARK: - Initializer
    init(
        id: UUID = UUID(),
        name: String,
        reflectionType: ReflectionType,
        cardOrder: [UUID] = [],
        isActive: Bool = false,
        isSystemTemplate: Bool = false
    ) {
        self.id = id
        self.name = name
        self.reflectionType = reflectionType
        self.cardOrder = cardOrder
        self.isActive = isActive
        self.isSystemTemplate = isSystemTemplate
        self.createdAt = Date()
        self.modifiedAt = Date()
    }
}

// MARK: - Validation
extension Template {
    var isValid: Bool {
        !name.trimmingCharacters(in: .whitespaces).isEmpty &&
        !cardOrder.isEmpty
    }

    var cardCount: Int {
        cardOrder.count
    }
}
```

**Database Schema**:
```
Template Table:
- id: UUID (Primary Key, Unique)
- name: String (Indexed)
- reflectionType: String (Enum raw value, Indexed)
- cardOrder: Data (Encoded [UUID])
- isActive: Bool (Indexed with reflectionType)
- isSystemTemplate: Bool
- createdAt: Date
- modifiedAt: Date
```

### 3.3 Reflection Model

**Purpose**: Stores a completed or draft reflection entry

```swift
import SwiftData
import Foundation

@Model
final class Reflection {
    // MARK: - Properties
    @Attribute(.unique) var id: UUID
    var date: Date // The date this reflection is for
    var reflectionType: Template.ReflectionType
    var templateId: UUID
    var templateName: String // Stored for historical reference
    var responses: [CardResponse]
    var tags: [String]
    var isDraft: Bool
    var wordCount: Int
    var createdAt: Date
    var modifiedAt: Date

    // MARK: - Initializer
    init(
        id: UUID = UUID(),
        date: Date,
        reflectionType: Template.ReflectionType,
        templateId: UUID,
        templateName: String,
        responses: [CardResponse] = [],
        tags: [String] = [],
        isDraft: Bool = true
    ) {
        self.id = id
        self.date = date
        self.reflectionType = reflectionType
        self.templateId = templateId
        self.templateName = templateName
        self.responses = responses
        self.tags = tags
        self.isDraft = isDraft
        self.wordCount = 0
        self.createdAt = Date()
        self.modifiedAt = Date()
    }

    // MARK: - Computed Properties
    var completionPercentage: Double {
        guard !responses.isEmpty else { return 0 }
        let completed = responses.filter { !$0.content.trimmingCharacters(in: .whitespaces).isEmpty }.count
        return Double(completed) / Double(responses.count)
    }
}

// MARK: - Supporting Types
struct CardResponse: Codable, Identifiable {
    var id: UUID { cardId }
    let cardId: UUID
    let cardTitle: String
    let cardPrompt: String
    var content: String

    init(cardId: UUID, cardTitle: String, cardPrompt: String, content: String = "") {
        self.cardId = cardId
        self.cardTitle = cardTitle
        self.cardPrompt = cardPrompt
        self.content = content
    }
}

// MARK: - Validation & Utilities
extension Reflection {
    func updateWordCount() {
        self.wordCount = responses.reduce(0) { total, response in
            total + response.content.split(separator: " ").count
        }
    }

    var allContent: String {
        responses.map { $0.content }.joined(separator: " ")
    }
}
```

**Database Schema**:
```
Reflection Table:
- id: UUID (Primary Key, Unique)
- date: Date (Indexed)
- reflectionType: String (Enum raw value, Indexed)
- templateId: UUID
- templateName: String
- responses: Data (Encoded [CardResponse])
- tags: Data (Encoded [String])
- isDraft: Bool (Indexed)
- wordCount: Int
- createdAt: Date
- modifiedAt: Date (Indexed)

Indexes:
- Compound index on (reflectionType, date, isDraft)
- Full-text index on responses content for search
```

### 3.4 AppSettings Model

**Purpose**: Store user preferences

```swift
import SwiftData
import Foundation

@Model
final class AppSettings {
    // MARK: - Properties
    @Attribute(.unique) var id: UUID
    var autoSaveInterval: TimeInterval // Seconds between auto-saves
    var defaultReflectionTime: Int // Hour of day (0-23)
    var enableNotifications: Bool
    var preferredColorScheme: String // "light", "dark", "system"
    var lastBackupDate: Date?
    var createdAt: Date
    var modifiedAt: Date

    // MARK: - Initializer
    init() {
        self.id = UUID()
        self.autoSaveInterval = 30 // 30 seconds
        self.defaultReflectionTime = 20 // 8 PM
        self.enableNotifications = false
        self.preferredColorScheme = "system"
        self.createdAt = Date()
        self.modifiedAt = Date()
    }
}
```

---

## 4. Module Specifications

### 4.1 CardManager

**Purpose**: CRUD operations for cards

**File**: `Services/CardManager.swift`

```swift
import SwiftData
import Foundation

@Observable
final class CardManager {
    // MARK: - Properties
    private let modelContext: ModelContext
    var cards: [Card] = []
    var isLoading: Bool = false
    var error: CardError?

    // MARK: - Initialization
    init(modelContext: ModelContext) {
        self.modelContext = modelContext
    }

    // MARK: - CRUD Operations

    /// Fetch all cards, sorted by modification date
    func fetchCards() async throws {
        isLoading = true
        defer { isLoading = false }

        let descriptor = FetchDescriptor<Card>(
            sortBy: [SortDescriptor(\.modifiedAt, order: .reverse)]
        )

        cards = try modelContext.fetch(descriptor)
    }

    /// Create a new card
    func createCard(
        title: String,
        promptText: String,
        placeholderText: String = "",
        cardType: Card.CardType = .text
    ) throws -> Card {
        let card = Card(
            title: title,
            promptText: promptText,
            placeholderText: placeholderText,
            cardType: cardType
        )

        guard card.isValid else {
            throw CardError.invalidCard
        }

        modelContext.insert(card)
        try modelContext.save()

        return card
    }

    /// Update an existing card
    func updateCard(
        _ card: Card,
        title: String? = nil,
        promptText: String? = nil,
        placeholderText: String? = nil,
        cardType: Card.CardType? = nil
    ) throws {
        if let title = title { card.title = title }
        if let promptText = promptText { card.promptText = promptText }
        if let placeholderText = placeholderText { card.placeholderText = placeholderText }
        if let cardType = cardType { card.cardType = cardType }

        card.modifiedAt = Date()

        guard card.isValid else {
            throw CardError.invalidCard
        }

        try modelContext.save()
    }

    /// Delete a card (if not used in templates)
    func deleteCard(_ card: Card) throws {
        // Check if card is used in any template
        let templateDescriptor = FetchDescriptor<Template>()
        let templates = try modelContext.fetch(templateDescriptor)

        let isUsed = templates.contains { template in
            template.cardOrder.contains(card.id)
        }

        if isUsed {
            throw CardError.cardInUse
        }

        if card.isSystemCard {
            throw CardError.cannotDeleteSystemCard
        }

        modelContext.delete(card)
        try modelContext.save()
    }

    /// Duplicate a card
    func duplicateCard(_ card: Card) throws -> Card {
        return try createCard(
            title: "\(card.title) (Copy)",
            promptText: card.promptText,
            placeholderText: card.placeholderText,
            cardType: card.cardType
        )
    }

    /// Get card by ID
    func getCard(by id: UUID) -> Card? {
        cards.first { $0.id == id }
    }

    /// Seed default cards on first launch
    func seedDefaultCards() throws {
        let defaults = DefaultCards.all

        for defaultCard in defaults {
            let card = Card(
                title: defaultCard.title,
                promptText: defaultCard.promptText,
                placeholderText: defaultCard.placeholderText,
                cardType: defaultCard.cardType,
                isSystemCard: true
            )
            modelContext.insert(card)
        }

        try modelContext.save()
    }
}

// MARK: - Errors
enum CardError: LocalizedError {
    case invalidCard
    case cardInUse
    case cannotDeleteSystemCard

    var errorDescription: String? {
        switch self {
        case .invalidCard:
            return "Card title and prompt cannot be empty."
        case .cardInUse:
            return "Cannot delete card that is used in templates."
        case .cannotDeleteSystemCard:
            return "System cards cannot be deleted."
        }
    }
}

// MARK: - Default Cards
struct DefaultCardDefinition {
    let title: String
    let promptText: String
    let placeholderText: String
    let cardType: Card.CardType
}

struct DefaultCards {
    static let all: [DefaultCardDefinition] = [
        // Daily Cards
        DefaultCardDefinition(
            title: "Daily Gratitude",
            promptText: "What are you grateful for today?",
            placeholderText: "I'm grateful for...",
            cardType: .bulletList
        ),
        DefaultCardDefinition(
            title: "Today's Wins",
            promptText: "What did you accomplish today?",
            placeholderText: "Today I...",
            cardType: .bulletList
        ),
        DefaultCardDefinition(
            title: "Challenges Faced",
            promptText: "What challenges did you face today?",
            placeholderText: "I struggled with...",
            cardType: .text
        ),
        DefaultCardDefinition(
            title: "Tomorrow's Focus",
            promptText: "What are your priorities for tomorrow?",
            placeholderText: "Tomorrow I will...",
            cardType: .checklist
        ),
        DefaultCardDefinition(
            title: "Mood & Energy",
            promptText: "How did you feel today? What was your energy level?",
            placeholderText: "I felt...",
            cardType: .text
        ),

        // Weekly Cards
        DefaultCardDefinition(
            title: "Weekly Review",
            promptText: "What were the highlights of this week?",
            placeholderText: "This week's highlights...",
            cardType: .bulletList
        ),
        DefaultCardDefinition(
            title: "Goals Progress",
            promptText: "What progress did you make on your goals?",
            placeholderText: "I made progress on...",
            cardType: .text
        ),
        DefaultCardDefinition(
            title: "Lessons Learned",
            promptText: "What did you learn this week?",
            placeholderText: "This week I learned...",
            cardType: .bulletList
        ),
        DefaultCardDefinition(
            title: "Next Week's Goals",
            promptText: "What do you want to accomplish next week?",
            placeholderText: "Next week I want to...",
            cardType: .numberedList
        ),

        // Monthly Cards
        DefaultCardDefinition(
            title: "Monthly Overview",
            promptText: "Summarize your month in a few sentences.",
            placeholderText: "This month was...",
            cardType: .text
        ),
        DefaultCardDefinition(
            title: "Major Accomplishments",
            promptText: "What were your biggest wins this month?",
            placeholderText: "This month I achieved...",
            cardType: .bulletList
        ),
        DefaultCardDefinition(
            title: "Habits & Patterns",
            promptText: "What patterns or habits did you notice?",
            placeholderText: "I noticed that...",
            cardType: .text
        ),

        // Quarterly Cards
        DefaultCardDefinition(
            title: "Quarterly Reflection",
            promptText: "Looking back on the past quarter, what stands out?",
            placeholderText: "This quarter...",
            cardType: .text
        ),
        DefaultCardDefinition(
            title: "Growth Areas",
            promptText: "In what areas did you grow the most?",
            placeholderText: "I grew in...",
            cardType: .bulletList
        ),

        // Yearly Cards
        DefaultCardDefinition(
            title: "Year in Review",
            promptText: "Describe your year in one paragraph.",
            placeholderText: "This year was...",
            cardType: .text
        ),
        DefaultCardDefinition(
            title: "Proudest Moments",
            promptText: "What moments are you most proud of this year?",
            placeholderText: "I'm proud of...",
            cardType: .bulletList
        ),
        DefaultCardDefinition(
            title: "Next Year's Vision",
            promptText: "What's your vision for next year?",
            placeholderText: "Next year I envision...",
            cardType: .text
        )
    ]
}
```

**Contract**:
```swift
protocol CardManaging {
    func fetchCards() async throws
    func createCard(title: String, promptText: String, placeholderText: String, cardType: Card.CardType) throws -> Card
    func updateCard(_ card: Card, title: String?, promptText: String?, placeholderText: String?, cardType: Card.CardType?) throws
    func deleteCard(_ card: Card) throws
    func duplicateCard(_ card: Card) throws -> Card
    func getCard(by id: UUID) -> Card?
    func seedDefaultCards() throws
}
```

### 4.2 TemplateManager

**Purpose**: Manage templates and their card relationships

**File**: `Services/TemplateManager.swift`

```swift
import SwiftData
import Foundation

@Observable
final class TemplateManager {
    // MARK: - Properties
    private let modelContext: ModelContext
    private let cardManager: CardManager
    var templates: [Template] = []
    var isLoading: Bool = false
    var error: TemplateError?

    // MARK: - Initialization
    init(modelContext: ModelContext, cardManager: CardManager) {
        self.modelContext = modelContext
        self.cardManager = cardManager
    }

    // MARK: - CRUD Operations

    /// Fetch all templates
    func fetchTemplates() async throws {
        isLoading = true
        defer { isLoading = false }

        let descriptor = FetchDescriptor<Template>(
            sortBy: [
                SortDescriptor(\.reflectionType),
                SortDescriptor(\.isActive, order: .reverse),
                SortDescriptor(\.modifiedAt, order: .reverse)
            ]
        )

        templates = try modelContext.fetch(descriptor)
    }

    /// Get templates for specific reflection type
    func getTemplates(for type: Template.ReflectionType) -> [Template] {
        templates.filter { $0.reflectionType == type }
    }

    /// Get active template for reflection type
    func getActiveTemplate(for type: Template.ReflectionType) -> Template? {
        templates.first { $0.reflectionType == type && $0.isActive }
    }

    /// Create new template
    func createTemplate(
        name: String,
        reflectionType: Template.ReflectionType,
        cardOrder: [UUID],
        setAsActive: Bool = false
    ) throws -> Template {
        // Validate card IDs exist
        for cardId in cardOrder {
            guard cardManager.getCard(by: cardId) != nil else {
                throw TemplateError.invalidCardReference(cardId)
            }
        }

        let template = Template(
            name: name,
            reflectionType: reflectionType,
            cardOrder: cardOrder,
            isActive: setAsActive
        )

        guard template.isValid else {
            throw TemplateError.invalidTemplate
        }

        // If setting as active, deactivate others
        if setAsActive {
            try deactivateAllTemplates(for: reflectionType)
        }

        modelContext.insert(template)
        try modelContext.save()

        return template
    }

    /// Update template
    func updateTemplate(
        _ template: Template,
        name: String? = nil,
        cardOrder: [UUID]? = nil
    ) throws {
        if let name = name { template.name = name }
        if let cardOrder = cardOrder {
            // Validate card IDs
            for cardId in cardOrder {
                guard cardManager.getCard(by: cardId) != nil else {
                    throw TemplateError.invalidCardReference(cardId)
                }
            }
            template.cardOrder = cardOrder
        }

        template.modifiedAt = Date()

        guard template.isValid else {
            throw TemplateError.invalidTemplate
        }

        try modelContext.save()
    }

    /// Set template as active
    func setActiveTemplate(_ template: Template) throws {
        try deactivateAllTemplates(for: template.reflectionType)
        template.isActive = true
        template.modifiedAt = Date()
        try modelContext.save()
    }

    /// Delete template
    func deleteTemplate(_ template: Template) throws {
        if template.isSystemTemplate {
            throw TemplateError.cannotDeleteSystemTemplate
        }

        modelContext.delete(template)
        try modelContext.save()
    }

    /// Duplicate template
    func duplicateTemplate(_ template: Template) throws -> Template {
        return try createTemplate(
            name: "\(template.name) (Copy)",
            reflectionType: template.reflectionType,
            cardOrder: template.cardOrder,
            setAsActive: false
        )
    }

    /// Get cards for template in order
    func getCards(for template: Template) -> [Card] {
        template.cardOrder.compactMap { cardId in
            cardManager.getCard(by: cardId)
        }
    }

    // MARK: - Private Helpers

    private func deactivateAllTemplates(for type: Template.ReflectionType) throws {
        let typedTemplates = getTemplates(for: type)
        for template in typedTemplates {
            template.isActive = false
        }
        try modelContext.save()
    }

    /// Seed default templates
    func seedDefaultTemplates() throws {
        try cardManager.fetchCards()

        for type in Template.ReflectionType.allCases {
            let defaultCardOrder = getDefaultCardOrder(for: type)
            let template = Template(
                name: "Default \(type.rawValue) Template",
                reflectionType: type,
                cardOrder: defaultCardOrder,
                isActive: true,
                isSystemTemplate: true
            )
            modelContext.insert(template)
        }

        try modelContext.save()
    }

    private func getDefaultCardOrder(for type: Template.ReflectionType) -> [UUID] {
        let cardTitles: [String]

        switch type {
        case .daily:
            cardTitles = ["Daily Gratitude", "Today's Wins", "Challenges Faced", "Tomorrow's Focus", "Mood & Energy"]
        case .weekly:
            cardTitles = ["Weekly Review", "Goals Progress", "Lessons Learned", "Next Week's Goals"]
        case .monthly:
            cardTitles = ["Monthly Overview", "Major Accomplishments", "Habits & Patterns"]
        case .quarterly:
            cardTitles = ["Quarterly Reflection", "Growth Areas"]
        case .yearly:
            cardTitles = ["Year in Review", "Proudest Moments", "Next Year's Vision"]
        }

        return cardTitles.compactMap { title in
            cardManager.cards.first { $0.title == title }?.id
        }
    }
}

// MARK: - Errors
enum TemplateError: LocalizedError {
    case invalidTemplate
    case invalidCardReference(UUID)
    case cannotDeleteSystemTemplate
    case noActiveTemplate(Template.ReflectionType)

    var errorDescription: String? {
        switch self {
        case .invalidTemplate:
            return "Template name cannot be empty and must have at least one card."
        case .invalidCardReference(let cardId):
            return "Card with ID \(cardId) does not exist."
        case .cannotDeleteSystemTemplate:
            return "System templates cannot be deleted."
        case .noActiveTemplate(let type):
            return "No active template found for \(type.rawValue) reflections."
        }
    }
}
```

### 4.3 ReflectionManager

**Purpose**: Create, save, and retrieve reflections

**File**: `Services/ReflectionManager.swift`

```swift
import SwiftData
import Foundation

@Observable
final class ReflectionManager {
    // MARK: - Properties
    private let modelContext: ModelContext
    private let templateManager: TemplateManager
    var reflections: [Reflection] = []
    var isLoading: Bool = false
    var error: ReflectionError?

    // MARK: - Initialization
    init(modelContext: ModelContext, templateManager: TemplateManager) {
        self.modelContext = modelContext
        self.templateManager = templateManager
    }

    // MARK: - CRUD Operations

    /// Fetch all reflections
    func fetchReflections() async throws {
        isLoading = true
        defer { isLoading = false }

        let descriptor = FetchDescriptor<Reflection>(
            sortBy: [SortDescriptor(\.date, order: .reverse)]
        )

        reflections = try modelContext.fetch(descriptor)
    }

    /// Get reflections for specific type
    func getReflections(for type: Template.ReflectionType) -> [Reflection] {
        reflections.filter { $0.reflectionType == type }
    }

    /// Get reflection for specific date and type
    func getReflection(for date: Date, type: Template.ReflectionType) -> Reflection? {
        reflections.first { reflection in
            Calendar.current.isDate(reflection.date, inSameDayAs: date) &&
            reflection.reflectionType == type
        }
    }

    /// Create new reflection
    func createReflection(
        for date: Date,
        type: Template.ReflectionType,
        template: Template? = nil
    ) throws -> Reflection {
        // Check if reflection already exists
        if let existing = getReflection(for: date, type: type) {
            return existing
        }

        // Get template (provided or active)
        let selectedTemplate = template ?? templateManager.getActiveTemplate(for: type)
        guard let selectedTemplate else {
            throw ReflectionError.noActiveTemplate(type)
        }

        // Create empty responses for each card
        let cards = templateManager.getCards(for: selectedTemplate)
        let responses = cards.map { card in
            CardResponse(
                cardId: card.id,
                cardTitle: card.title,
                cardPrompt: card.promptText,
                content: ""
            )
        }

        let reflection = Reflection(
            date: date,
            reflectionType: type,
            templateId: selectedTemplate.id,
            templateName: selectedTemplate.name,
            responses: responses
        )

        modelContext.insert(reflection)
        try modelContext.save()

        return reflection
    }

    /// Update reflection content
    func updateReflection(
        _ reflection: Reflection,
        responses: [CardResponse]? = nil,
        tags: [String]? = nil,
        isDraft: Bool? = nil
    ) throws {
        if let responses = responses { reflection.responses = responses }
        if let tags = tags { reflection.tags = tags }
        if let isDraft = isDraft { reflection.isDraft = isDraft }

        reflection.updateWordCount()
        reflection.modifiedAt = Date()

        try modelContext.save()
    }

    /// Update single card response
    func updateCardResponse(
        in reflection: Reflection,
        cardId: UUID,
        content: String
    ) throws {
        if let index = reflection.responses.firstIndex(where: { $0.cardId == cardId }) {
            reflection.responses[index].content = content
            reflection.updateWordCount()
            reflection.modifiedAt = Date()
            try modelContext.save()
        }
    }

    /// Delete reflection
    func deleteReflection(_ reflection: Reflection) throws {
        modelContext.delete(reflection)
        try modelContext.save()
    }

    /// Get previous reflection of same type
    func getPreviousReflection(
        before date: Date,
        type: Template.ReflectionType
    ) -> Reflection? {
        let sameTypeReflections = getReflections(for: type)
            .filter { $0.date < date && !$0.isDraft }
            .sorted { $0.date > $1.date }

        return sameTypeReflections.first
    }

    /// Get all previous reflections of same type (for navigation)
    func getPreviousReflections(
        before date: Date,
        type: Template.ReflectionType,
        limit: Int = 10
    ) -> [Reflection] {
        let sameTypeReflections = getReflections(for: type)
            .filter { $0.date < date && !$0.isDraft }
            .sorted { $0.date > $1.date }

        return Array(sameTypeReflections.prefix(limit))
    }

    /// Get reflection statistics
    func getStatistics() -> ReflectionStatistics {
        let total = reflections.filter { !$0.isDraft }.count
        let drafts = reflections.filter { $0.isDraft }.count
        let totalWords = reflections.filter { !$0.isDraft }.reduce(0) { $0 + $1.wordCount }

        let dailyCount = reflections.filter { $0.reflectionType == .daily && !$0.isDraft }.count
        let weeklyCount = reflections.filter { $0.reflectionType == .weekly && !$0.isDraft }.count
        let monthlyCount = reflections.filter { $0.reflectionType == .monthly && !$0.isDraft }.count
        let quarterlyCount = reflections.filter { $0.reflectionType == .quarterly && !$0.isDraft }.count
        let yearlyCount = reflections.filter { $0.reflectionType == .yearly && !$0.isDraft }.count

        return ReflectionStatistics(
            totalReflections: total,
            draftReflections: drafts,
            totalWords: totalWords,
            dailyCount: dailyCount,
            weeklyCount: weeklyCount,
            monthlyCount: monthlyCount,
            quarterlyCount: quarterlyCount,
            yearlyCount: yearlyCount
        )
    }
}

// MARK: - Supporting Types
struct ReflectionStatistics {
    let totalReflections: Int
    let draftReflections: Int
    let totalWords: Int
    let dailyCount: Int
    let weeklyCount: Int
    let monthlyCount: Int
    let quarterlyCount: Int
    let yearlyCount: Int
}

// MARK: - Errors
enum ReflectionError: LocalizedError {
    case noActiveTemplate(Template.ReflectionType)
    case reflectionNotFound

    var errorDescription: String? {
        switch self {
        case .noActiveTemplate(let type):
            return "No active template for \(type.rawValue) reflections."
        case .reflectionNotFound:
            return "Reflection not found."
        }
    }
}
```

### 4.4 SearchManager

**Purpose**: Full-text search across reflections

**File**: `Services/SearchManager.swift`

```swift
import SwiftData
import Foundation

@Observable
final class SearchManager {
    // MARK: - Properties
    private let modelContext: ModelContext
    var searchResults: [Reflection] = []
    var isSearching: Bool = false
    var recentSearches: [String] = []

    // MARK: - Initialization
    init(modelContext: ModelContext) {
        self.modelContext = modelContext
        loadRecentSearches()
    }

    // MARK: - Search Operations

    /// Perform full-text search
    func search(
        query: String,
        filters: SearchFilters = SearchFilters()
    ) async throws {
        guard !query.trimmingCharacters(in: .whitespaces).isEmpty else {
            searchResults = []
            return
        }

        isSearching = true
        defer { isSearching = false }

        // Save to recent searches
        addToRecentSearches(query)

        // Build predicate
        var predicates: [Predicate<Reflection>] = []

        // Text search predicate (searches in all card responses)
        let searchPredicate = #Predicate<Reflection> { reflection in
            reflection.responses.contains { response in
                response.content.localizedStandardContains(query)
            }
        }
        predicates.append(searchPredicate)

        // Type filter
        if let types = filters.reflectionTypes, !types.isEmpty {
            let typePredicate = #Predicate<Reflection> { reflection in
                types.contains(reflection.reflectionType)
            }
            predicates.append(typePredicate)
        }

        // Date range filter
        if let startDate = filters.startDate {
            let startPredicate = #Predicate<Reflection> { reflection in
                reflection.date >= startDate
            }
            predicates.append(startPredicate)
        }

        if let endDate = filters.endDate {
            let endPredicate = #Predicate<Reflection> { reflection in
                reflection.date <= endDate
            }
            predicates.append(endPredicate)
        }

        // Draft filter
        if !filters.includeDrafts {
            let draftPredicate = #Predicate<Reflection> { reflection in
                reflection.isDraft == false
            }
            predicates.append(draftPredicate)
        }

        // Tag filter
        if let tags = filters.tags, !tags.isEmpty {
            let tagPredicate = #Predicate<Reflection> { reflection in
                tags.contains { tag in
                    reflection.tags.contains(tag)
                }
            }
            predicates.append(tagPredicate)
        }

        // Combine predicates
        let combinedPredicate = predicates.reduce(into: searchPredicate) { result, predicate in
            result = #Predicate<Reflection> { reflection in
                result.evaluate(reflection) && predicate.evaluate(reflection)
            }
        }

        let descriptor = FetchDescriptor<Reflection>(
            predicate: combinedPredicate,
            sortBy: [SortDescriptor(\.date, order: .reverse)]
        )

        searchResults = try modelContext.fetch(descriptor)
    }

    /// Clear search results
    func clearSearch() {
        searchResults = []
    }

    /// Get search suggestions based on query
    func getSuggestions(for query: String) -> [String] {
        // Return recent searches that match
        return recentSearches.filter { search in
            search.localizedCaseInsensitiveContains(query)
        }
    }

    // MARK: - Recent Searches

    private func addToRecentSearches(_ query: String) {
        let trimmed = query.trimmingCharacters(in: .whitespaces)
        guard !trimmed.isEmpty else { return }

        // Remove if already exists
        recentSearches.removeAll { $0 == trimmed }

        // Add to beginning
        recentSearches.insert(trimmed, at: 0)

        // Keep only last 20
        if recentSearches.count > 20 {
            recentSearches = Array(recentSearches.prefix(20))
        }

        saveRecentSearches()
    }

    func clearRecentSearches() {
        recentSearches = []
        saveRecentSearches()
    }

    private func saveRecentSearches() {
        UserDefaults.standard.set(recentSearches, forKey: "recentSearches")
    }

    private func loadRecentSearches() {
        recentSearches = UserDefaults.standard.stringArray(forKey: "recentSearches") ?? []
    }
}

// MARK: - Search Filters
struct SearchFilters {
    var reflectionTypes: [Template.ReflectionType]?
    var startDate: Date?
    var endDate: Date?
    var tags: [String]?
    var includeDrafts: Bool = false

    var isActive: Bool {
        reflectionTypes != nil ||
        startDate != nil ||
        endDate != nil ||
        tags != nil ||
        includeDrafts
    }
}
```

### 4.5 ExportManager

**Purpose**: Export reflections as markdown files in ZIP format

**File**: `Services/ExportManager.swift`

```swift
import Foundation
import ZipArchive

@Observable
final class ExportManager {
    // MARK: - Properties
    var isExporting: Bool = false
    var exportProgress: Double = 0.0
    var error: ExportError?

    // MARK: - Export Operations

    /// Export reflections to ZIP file
    func exportReflections(
        _ reflections: [Reflection],
        cardManager: CardManager
    ) async throws -> URL {
        isExporting = true
        exportProgress = 0.0
        defer {
            isExporting = false
            exportProgress = 0.0
        }

        guard !reflections.isEmpty else {
            throw ExportError.noReflections
        }

        // Create temporary directory
        let tempDir = FileManager.default.temporaryDirectory
            .appendingPathComponent(UUID().uuidString, isDirectory: true)
        try FileManager.default.createDirectory(at: tempDir, withIntermediateDirectories: true)

        // Create reflections directory structure
        let reflectionsDir = tempDir.appendingPathComponent("Reflections", isDirectory: true)
        try FileManager.default.createDirectory(at: reflectionsDir, withIntermediateDirectories: true)

        // Export each reflection
        let total = Double(reflections.count)
        for (index, reflection) in reflections.enumerated() {
            try await exportReflection(reflection, to: reflectionsDir, cardManager: cardManager)
            exportProgress = Double(index + 1) / total
        }

        // Create README
        try createReadme(in: tempDir, reflectionCount: reflections.count)

        // Create ZIP archive
        let zipURL = FileManager.default.temporaryDirectory
            .appendingPathComponent("reflections_export_\(Date().ISO8601Format()).zip")

        guard SSZipArchive.createZipFile(atPath: zipURL.path, withContentsOfDirectory: tempDir.path) else {
            throw ExportError.zipCreationFailed
        }

        // Clean up temp directory
        try? FileManager.default.removeItem(at: tempDir)

        return zipURL
    }

    /// Export single reflection as markdown
    private func exportReflection(
        _ reflection: Reflection,
        to directory: URL,
        cardManager: CardManager
    ) async throws {
        let markdown = formatAsMarkdown(reflection, cardManager: cardManager)

        // Create year/month directory structure
        let dateComponents = Calendar.current.dateComponents([.year, .month], from: reflection.date)
        guard let year = dateComponents.year, let month = dateComponents.month else {
            throw ExportError.invalidDate
        }

        let yearDir = directory.appendingPathComponent(String(year), isDirectory: true)
        let monthDir = yearDir.appendingPathComponent(String(format: "%02d", month), isDirectory: true)

        try FileManager.default.createDirectory(at: monthDir, withIntermediateDirectories: true)

        // Create filename: YYYY-MM-DD-type.md
        let dateString = reflection.date.ISO8601Format(.iso8601Date(timeZone: .current))
        let filename = "\(dateString)-\(reflection.reflectionType.rawValue.lowercased()).md"
        let fileURL = monthDir.appendingPathComponent(filename)

        try markdown.write(to: fileURL, atomically: true, encoding: .utf8)
    }

    /// Format reflection as markdown
    private func formatAsMarkdown(
        _ reflection: Reflection,
        cardManager: CardManager
    ) -> String {
        var markdown = ""

        // Title
        let dateString = reflection.date.formatted(date: .long, time: .omitted)
        markdown += "# \(reflection.reflectionType.rawValue) Reflection - \(dateString)\n\n"

        // Metadata
        markdown += "**Template**: \(reflection.templateName)\n"
        markdown += "**Created**: \(reflection.createdAt.formatted(date: .long, time: .shortened))\n"
        if !reflection.tags.isEmpty {
            markdown += "**Tags**: \(reflection.tags.joined(separator: ", "))\n"
        }
        markdown += "**Word Count**: \(reflection.wordCount)\n\n"

        markdown += "---\n\n"

        // Card responses
        for response in reflection.responses {
            markdown += "## \(response.cardTitle)\n\n"
            markdown += "*\(response.cardPrompt)*\n\n"

            if !response.content.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                markdown += "\(response.content)\n\n"
            } else {
                markdown += "*No response*\n\n"
            }
        }

        // Footer
        markdown += "---\n\n"
        markdown += "*Exported from Daily Reflections app on \(Date().formatted(date: .long, time: .shortened))*\n"

        return markdown
    }

    /// Create README file
    private func createReadme(in directory: URL, reflectionCount: Int) throws {
        var readme = "# Daily Reflections Export\n\n"
        readme += "This archive contains \(reflectionCount) reflection(s) exported from the Daily Reflections app.\n\n"
        readme += "## Structure\n\n"
        readme += "Reflections are organized by year and month:\n\n"
        readme += "```\n"
        readme += "Reflections/\n"
        readme += "  YYYY/\n"
        readme += "    MM/\n"
        readme += "      YYYY-MM-DD-type.md\n"
        readme += "```\n\n"
        readme += "## File Format\n\n"
        readme += "Each reflection is saved as a Markdown file with the following naming convention:\n\n"
        readme += "- `YYYY-MM-DD-daily.md` - Daily reflection\n"
        readme += "- `YYYY-MM-DD-weekly.md` - Weekly reflection\n"
        readme += "- `YYYY-MM-DD-monthly.md` - Monthly reflection\n"
        readme += "- `YYYY-MM-DD-quarterly.md` - Quarterly reflection\n"
        readme += "- `YYYY-MM-DD-yearly.md` - Yearly reflection\n\n"
        readme += "## Export Details\n\n"
        readme += "- **Export Date**: \(Date().formatted(date: .long, time: .shortened))\n"
        readme += "- **Total Reflections**: \(reflectionCount)\n"
        readme += "- **Format Version**: 1.0\n"

        let readmeURL = directory.appendingPathComponent("README.md")
        try readme.write(to: readmeURL, atomically: true, encoding: .utf8)
    }
}

// MARK: - Errors
enum ExportError: LocalizedError {
    case noReflections
    case zipCreationFailed
    case invalidDate
    case fileWriteFailed

    var errorDescription: String? {
        switch self {
        case .noReflections:
            return "No reflections to export."
        case .zipCreationFailed:
            return "Failed to create ZIP archive."
        case .invalidDate:
            return "Invalid reflection date."
        case .fileWriteFailed:
            return "Failed to write file."
        }
    }
}
```

**Note**: Add `ZipArchive` package dependency via SPM:
```
https://github.com/ZipArchive/ZipArchive.git
```

---

## 5. User Interface Specifications

### 5.1 HomeView

**Purpose**: Main dashboard for accessing all app features

**File**: `Views/HomeView.swift`

**Layout**:
```
┌─────────────────────────────────────────┐
│  Daily Reflections          [Search]    │ <- Navigation Bar
├─────────────────────────────────────────┤
│                                         │
│  Create New Reflection                  │
│  ┌────────┬────────┬────────┬────────┐│
│  │ Daily  │ Weekly │Monthly │Quarter │ │ <- Quick Action Grid
│  │   🌞   │   📅   │   📆   │   📊   │ │
│  └────────┴────────┴────────┴────────┘│
│  ┌────────┐                            │
│  │ Yearly │                            │
│  │   ⭐   │                            │
│  └────────┘                            │
│                                         │
│  Recent Reflections                    │ <- Section Header
│  ┌─────────────────────────────────┐  │
│  │ Jan 9, 2026 - Daily           › │  │ <- Reflection Row
│  │ "I'm grateful for..."           │  │
│  ├─────────────────────────────────┤  │
│  │ Jan 6, 2026 - Weekly          › │  │
│  │ "This week's highlights..."     │  │
│  └─────────────────────────────────┘  │
│                                         │
│  Statistics                            │
│  📝 42 reflections  📊 12,450 words    │
│                                         │
└─────────────────────────────────────────┘
│ Home │ Library │ Settings │            │ <- Tab Bar
└─────────────────────────────────────────┘
```

**SwiftUI Structure**:
```swift
import SwiftUI

struct HomeView: View {
    @Environment(\.modelContext) private var modelContext
    @State private var viewModel: HomeViewModel
    @State private var showingSearch = false

    var body: some View {
        NavigationStack {
            ScrollView {
                VStack(spacing: 24) {
                    // Quick Actions Section
                    VStack(alignment: .leading, spacing: 12) {
                        Text("Create New Reflection")
                            .font(.title2)
                            .fontWeight(.semibold)

                        ReflectionTypeGrid(
                            onSelect: { type in
                                viewModel.createReflection(type: type)
                            }
                        )
                    }
                    .padding(.horizontal)

                    Divider()

                    // Recent Reflections Section
                    VStack(alignment: .leading, spacing: 12) {
                        HStack {
                            Text("Recent Reflections")
                                .font(.title2)
                                .fontWeight(.semibold)

                            Spacer()

                            NavigationLink("See All") {
                                AllReflectionsView()
                            }
                            .font(.subheadline)
                        }

                        if viewModel.recentReflections.isEmpty {
                            EmptyReflectionsView()
                        } else {
                            ForEach(viewModel.recentReflections.prefix(5)) { reflection in
                                NavigationLink(value: reflection) {
                                    ReflectionRowView(reflection: reflection)
                                }
                            }
                        }
                    }
                    .padding(.horizontal)

                    Divider()

                    // Statistics Section
                    StatisticsView(statistics: viewModel.statistics)
                        .padding(.horizontal)
                }
                .padding(.vertical)
            }
            .navigationTitle("Daily Reflections")
            .navigationDestination(for: Reflection.self) { reflection in
                EditorView(reflection: reflection)
            }
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button {
                        showingSearch = true
                    } label: {
                        Image(systemName: "magnifyingglass")
                    }
                }
            }
            .sheet(isPresented: $showingSearch) {
                SearchView()
            }
        }
        .task {
            await viewModel.loadData()
        }
    }
}

// MARK: - Reflection Type Grid
struct ReflectionTypeGrid: View {
    let onSelect: (Template.ReflectionType) -> Void

    private let columns = [
        GridItem(.flexible()),
        GridItem(.flexible()),
        GridItem(.flexible()),
        GridItem(.flexible())
    ]

    var body: some View {
        LazyVGrid(columns: columns, spacing: 16) {
            ForEach(Template.ReflectionType.allCases, id: \.self) { type in
                ReflectionTypeCard(type: type) {
                    onSelect(type)
                }
            }
        }
    }
}

// MARK: - Reflection Type Card
struct ReflectionTypeCard: View {
    let type: Template.ReflectionType
    let action: () -> Void

    var body: some View {
        Button(action: action) {
            VStack(spacing: 8) {
                Image(systemName: type.icon)
                    .font(.system(size: 32))
                    .foregroundStyle(Color(type.color))

                Text(type.rawValue)
                    .font(.caption)
                    .fontWeight(.medium)
                    .foregroundStyle(.primary)
            }
            .frame(maxWidth: .infinity)
            .frame(height: 100)
            .background(Color(type.color).opacity(0.1))
            .cornerRadius(12)
        }
    }
}

// MARK: - Reflection Row
struct ReflectionRowView: View {
    let reflection: Reflection

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            HStack {
                Text(reflection.date.formatted(date: .abbreviated, time: .omitted))
                    .font(.headline)

                Spacer()

                Text(reflection.reflectionType.rawValue)
                    .font(.caption)
                    .padding(.horizontal, 8)
                    .padding(.vertical, 4)
                    .background(Color(reflection.reflectionType.color).opacity(0.2))
                    .cornerRadius(4)
            }

            if let firstResponse = reflection.responses.first(where: { !$0.content.isEmpty }) {
                Text(firstResponse.content)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
                    .lineLimit(2)
            }

            if reflection.isDraft {
                Label("Draft", systemImage: "pencil")
                    .font(.caption)
                    .foregroundStyle(.orange)
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .black.opacity(0.05), radius: 8, x: 0, y: 2)
    }
}

// MARK: - Empty State
struct EmptyReflectionsView: View {
    var body: some View {
        VStack(spacing: 16) {
            Image(systemName: "book.closed")
                .font(.system(size: 48))
                .foregroundStyle(.secondary)

            Text("No reflections yet")
                .font(.headline)

            Text("Start your first reflection above")
                .font(.subheadline)
                .foregroundStyle(.secondary)
        }
        .frame(maxWidth: .infinity)
        .padding(.vertical, 40)
    }
}

// MARK: - Statistics View
struct StatisticsView: View {
    let statistics: ReflectionStatistics

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("Statistics")
                .font(.title2)
                .fontWeight(.semibold)

            HStack(spacing: 20) {
                StatisticItem(
                    icon: "doc.text",
                    value: "\(statistics.totalReflections)",
                    label: "Reflections"
                )

                StatisticItem(
                    icon: "text.word.spacing",
                    value: "\(statistics.totalWords.formatted())",
                    label: "Words"
                )

                StatisticItem(
                    icon: "calendar",
                    value: "\(statistics.dailyCount)",
                    label: "Daily"
                )
            }
        }
        .padding()
        .background(Color(.secondarySystemBackground))
        .cornerRadius(12)
    }
}

struct StatisticItem: View {
    let icon: String
    let value: String
    let label: String

    var body: some View {
        VStack(spacing: 4) {
            Image(systemName: icon)
                .font(.title3)
                .foregroundStyle(.blue)

            Text(value)
                .font(.title3)
                .fontWeight(.semibold)

            Text(label)
                .font(.caption)
                .foregroundStyle(.secondary)
        }
        .frame(maxWidth: .infinity)
    }
}
```

### 5.2 EditorView

**Purpose**: Write and edit reflections with card-based interface

**File**: `Views/EditorView.swift`

**Layout**:
```
┌─────────────────────────────────────────┐
│  < Daily Reflection     [Previous] [✓]  │ <- Navigation Bar
├─────────────────────────────────────────┤
│                                         │
│  January 9, 2026                        │ <- Date Header
│  Default Daily Template                 │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ Daily Gratitude                   │ │ <- Card 1
│  │ What are you grateful for today?  │ │
│  │                                   │ │
│  │ [Text input area...]              │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ Today's Wins                      │ │ <- Card 2
│  │ What did you accomplish today?    │ │
│  │                                   │ │
│  │ • [Bullet point 1...]             │ │
│  │ • [Bullet point 2...]             │ │
│  └───────────────────────────────────┘ │
│                                         │
│  [More cards...]                        │
│                                         │
│  Auto-saved 2 minutes ago              │ <- Status Bar
└─────────────────────────────────────────┘
```

**SwiftUI Structure**:
```swift
import SwiftUI

struct EditorView: View {
    @Environment(\.dismiss) private var dismiss
    @Environment(\.modelContext) private var modelContext
    @State private var viewModel: EditorViewModel
    @State private var showingPreviousReflection = false

    let reflection: Reflection

    init(reflection: Reflection) {
        self.reflection = reflection
        self._viewModel = State(initialValue: EditorViewModel(reflection: reflection))
    }

    var body: some View {
        ScrollView {
            VStack(spacing: 0) {
                // Date and Template Header
                VStack(alignment: .leading, spacing: 8) {
                    Text(reflection.date.formatted(date: .complete, time: .omitted))
                        .font(.title2)
                        .fontWeight(.semibold)

                    Text(reflection.templateName)
                        .font(.subheadline)
                        .foregroundStyle(.secondary)

                    if reflection.isDraft {
                        Label("Draft", systemImage: "pencil")
                            .font(.caption)
                            .foregroundStyle(.orange)
                    }
                }
                .frame(maxWidth: .infinity, alignment: .leading)
                .padding()
                .background(Color(.secondarySystemBackground))

                // Card Responses
                LazyVStack(spacing: 16) {
                    ForEach(Array(viewModel.responses.enumerated()), id: \.element.id) { index, response in
                        CardEditorView(
                            response: $viewModel.responses[index],
                            cardType: viewModel.getCardType(for: response.cardId)
                        )
                    }
                }
                .padding()
            }
        }
        .navigationTitle(reflection.reflectionType.rawValue)
        .navigationBarTitleDisplayMode(.inline)
        .toolbar {
            ToolbarItem(placement: .navigationBarTrailing) {
                Button {
                    showingPreviousReflection = true
                } label: {
                    Label("Previous", systemImage: "arrow.left.circle")
                }
            }

            ToolbarItem(placement: .navigationBarTrailing) {
                Button {
                    viewModel.markAsComplete()
                    dismiss()
                } label: {
                    Image(systemName: "checkmark")
                        .fontWeight(.semibold)
                }
            }
        }
        .safeAreaInset(edge: .bottom) {
            AutoSaveStatusView(
                lastSaved: viewModel.lastSaved,
                isSaving: viewModel.isSaving
            )
        }
        .sheet(isPresented: $showingPreviousReflection) {
            PreviousReflectionView(
                currentReflection: reflection,
                viewModel: viewModel
            )
        }
        .task {
            await viewModel.startAutoSave()
        }
        .onDisappear {
            viewModel.stopAutoSave()
        }
    }
}

// MARK: - Card Editor View
struct CardEditorView: View {
    @Binding var response: CardResponse
    let cardType: Card.CardType

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            // Card Header
            VStack(alignment: .leading, spacing: 4) {
                Text(response.cardTitle)
                    .font(.headline)

                Text(response.cardPrompt)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
                    .italic()
            }

            // Card Content Editor
            switch cardType {
            case .text:
                TextEditorCard(content: $response.content)
            case .bulletList:
                BulletListEditorCard(content: $response.content)
            case .numberedList:
                NumberedListEditorCard(content: $response.content)
            case .checklist:
                ChecklistEditorCard(content: $response.content)
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .black.opacity(0.05), radius: 8, x: 0, y: 2)
    }
}

// MARK: - Text Editor Card
struct TextEditorCard: View {
    @Binding var content: String
    @FocusState private var isFocused: Bool

    var body: some View {
        ZStack(alignment: .topLeading) {
            if content.isEmpty {
                Text("Start writing...")
                    .foregroundStyle(.tertiary)
                    .padding(.vertical, 8)
                    .padding(.horizontal, 4)
            }

            TextEditor(text: $content)
                .focused($isFocused)
                .frame(minHeight: 120)
                .scrollContentBackground(.hidden)
        }
        .padding(8)
        .background(Color(.secondarySystemBackground))
        .cornerRadius(8)
    }
}

// MARK: - Auto Save Status
struct AutoSaveStatusView: View {
    let lastSaved: Date?
    let isSaving: Bool

    var body: some View {
        HStack {
            if isSaving {
                ProgressView()
                    .scaleEffect(0.8)
                Text("Saving...")
                    .font(.caption)
                    .foregroundStyle(.secondary)
            } else if let lastSaved = lastSaved {
                Image(systemName: "checkmark.circle.fill")
                    .foregroundStyle(.green)
                Text("Saved \(lastSaved.formatted(.relative(presentation: .named)))")
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
        }
        .padding(.vertical, 8)
        .padding(.horizontal, 16)
        .background(.ultraThinMaterial)
    }
}
```

### 5.3 PreviousReflectionView

**Purpose**: Display previous reflection while writing

**File**: `Views/PreviousReflectionView.swift`

**Layout (iPhone - Bottom Sheet)**:
```
┌─────────────────────────────────────────┐
│ Current reflection being edited above   │
├═════════════════════════════════════════┤
│  ──────  Previous Reflection            │ <- Drag Handle
│                                         │
│  < December 9, 2025 - Daily         >  │ <- Navigation
│                                         │
│  Daily Gratitude                        │
│  "I'm grateful for my health..."        │
│                                         │
│  Today's Wins                           │
│  "• Completed project milestone..."     │
│                                         │
└─────────────────────────────────────────┘
```

**SwiftUI Structure**:
```swift
struct PreviousReflectionView: View {
    @Environment(\.dismiss) private var dismiss
    let currentReflection: Reflection
    @State var viewModel: EditorViewModel
    @State private var selectedPreviousReflection: Reflection?
    @State private var previousReflections: [Reflection] = []
    @State private var currentIndex = 0

    var body: some View {
        NavigationStack {
            VStack(spacing: 0) {
                // Navigation Controls
                if !previousReflections.isEmpty {
                    HStack {
                        Button {
                            navigateBackward()
                        } label: {
                            Image(systemName: "chevron.left")
                                .font(.title3)
                        }
                        .disabled(currentIndex >= previousReflections.count - 1)

                        Spacer()

                        if let reflection = selectedPreviousReflection {
                            Text(reflection.date.formatted(date: .abbreviated, time: .omitted))
                                .font(.headline)
                        }

                        Spacer()

                        Button {
                            navigateForward()
                        } label: {
                            Image(systemName: "chevron.right")
                                .font(.title3)
                        }
                        .disabled(currentIndex <= 0)
                    }
                    .padding()
                    .background(Color(.secondarySystemBackground))
                }

                // Previous Reflection Content
                if let reflection = selectedPreviousReflection {
                    ScrollView {
                        VStack(spacing: 16) {
                            ForEach(reflection.responses) { response in
                                PreviousCardView(response: response)
                            }
                        }
                        .padding()
                    }
                } else {
                    ContentUnavailableView(
                        "No Previous Reflections",
                        systemImage: "doc.text.magnifyingglass",
                        description: Text("This is your first \(currentReflection.reflectionType.rawValue.lowercased()) reflection")
                    )
                }
            }
            .navigationTitle("Previous Reflection")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Done") {
                        dismiss()
                    }
                }
            }
        }
        .task {
            await loadPreviousReflections()
        }
    }

    private func loadPreviousReflections() async {
        previousReflections = viewModel.getPreviousReflections()
        if !previousReflections.isEmpty {
            selectedPreviousReflection = previousReflections[0]
        }
    }

    private func navigateForward() {
        guard currentIndex > 0 else { return }
        currentIndex -= 1
        selectedPreviousReflection = previousReflections[currentIndex]
    }

    private func navigateBackward() {
        guard currentIndex < previousReflections.count - 1 else { return }
        currentIndex += 1
        selectedPreviousReflection = previousReflections[currentIndex]
    }
}

// MARK: - Previous Card View (Read-only)
struct PreviousCardView: View {
    let response: CardResponse

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text(response.cardTitle)
                .font(.headline)

            Text(response.cardPrompt)
                .font(.caption)
                .foregroundStyle(.secondary)
                .italic()

            if !response.content.isEmpty {
                Text(response.content)
                    .font(.body)
                    .padding()
                    .frame(maxWidth: .infinity, alignment: .leading)
                    .background(Color(.secondarySystemBackground))
                    .cornerRadius(8)
            } else {
                Text("No response")
                    .font(.body)
                    .foregroundStyle(.tertiary)
                    .italic()
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .black.opacity(0.05), radius: 4, x: 0, y: 2)
    }
}
```

### 5.4 SearchView

**Purpose**: Search and filter reflections

**File**: `Views/SearchView.swift`

```swift
struct SearchView: View {
    @Environment(\.dismiss) private var dismiss
    @Environment(\.modelContext) private var modelContext
    @State private var viewModel: SearchViewModel
    @State private var searchText = ""
    @State private var showingFilters = false

    var body: some View {
        NavigationStack {
            VStack(spacing: 0) {
                // Search Bar
                HStack {
                    Image(systemName: "magnifyingglass")
                        .foregroundStyle(.secondary)

                    TextField("Search reflections...", text: $searchText)
                        .textFieldStyle(.plain)
                        .onSubmit {
                            Task {
                                await viewModel.search(query: searchText)
                            }
                        }

                    if !searchText.isEmpty {
                        Button {
                            searchText = ""
                            viewModel.clearSearch()
                        } label: {
                            Image(systemName: "xmark.circle.fill")
                                .foregroundStyle(.secondary)
                        }
                    }

                    Button {
                        showingFilters = true
                    } label: {
                        Image(systemName: "line.3.horizontal.decrease.circle")
                            .foregroundStyle(viewModel.filters.isActive ? .blue : .secondary)
                    }
                }
                .padding()
                .background(Color(.secondarySystemBackground))

                // Search Results
                if viewModel.isSearching {
                    ProgressView()
                        .frame(maxWidth: .infinity, maxHeight: .infinity)
                } else if searchText.isEmpty {
                    // Recent Searches
                    RecentSearchesView(
                        searches: viewModel.recentSearches,
                        onSelect: { query in
                            searchText = query
                            Task {
                                await viewModel.search(query: query)
                            }
                        },
                        onClear: {
                            viewModel.clearRecentSearches()
                        }
                    )
                } else if viewModel.searchResults.isEmpty {
                    ContentUnavailableView.search
                } else {
                    ScrollView {
                        LazyVStack(spacing: 12) {
                            ForEach(viewModel.searchResults) { reflection in
                                NavigationLink(value: reflection) {
                                    SearchResultRow(
                                        reflection: reflection,
                                        searchQuery: searchText
                                    )
                                }
                            }
                        }
                        .padding()
                    }
                }
            }
            .navigationTitle("Search")
            .navigationBarTitleDisplayMode(.inline)
            .navigationDestination(for: Reflection.self) { reflection in
                EditorView(reflection: reflection)
            }
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Done") {
                        dismiss()
                    }
                }
            }
            .sheet(isPresented: $showingFilters) {
                SearchFiltersView(filters: $viewModel.filters)
            }
        }
    }
}
```

### 5.5 TemplateBuilderView

**Purpose**: Create and edit templates by combining cards

**File**: `Views/TemplateBuilderView.swift`

```swift
struct TemplateBuilderView: View {
    @Environment(\.dismiss) private var dismiss
    @State private var viewModel: TemplateBuilderViewModel
    @State private var templateName: String
    @State private var selectedCards: [Card] = []
    @State private var showingCardPicker = false

    let template: Template?
    let reflectionType: Template.ReflectionType

    init(template: Template? = nil, reflectionType: Template.ReflectionType) {
        self.template = template
        self.reflectionType = reflectionType
        self._templateName = State(initialValue: template?.name ?? "")
        self._viewModel = State(initialValue: TemplateBuilderViewModel(template: template, reflectionType: reflectionType))
    }

    var body: some View {
        NavigationStack {
            Form {
                Section("Template Details") {
                    TextField("Template Name", text: $templateName)

                    HStack {
                        Text("Type")
                        Spacer()
                        Text(reflectionType.rawValue)
                            .foregroundStyle(.secondary)
                    }
                }

                Section {
                    ForEach(selectedCards) { card in
                        CardRow(card: card)
                    }
                    .onMove { from, to in
                        selectedCards.move(fromOffsets: from, toOffset: to)
                    }
                    .onDelete { indexSet in
                        selectedCards.remove(atOffsets: indexSet)
                    }

                    Button {
                        showingCardPicker = true
                    } label: {
                        Label("Add Card", systemImage: "plus.circle.fill")
                    }
                } header: {
                    Text("Cards (\(selectedCards.count))")
                } footer: {
                    Text("Drag to reorder cards. Swipe to delete.")
                }
            }
            .navigationTitle(template == nil ? "New Template" : "Edit Template")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button("Cancel") {
                        dismiss()
                    }
                }

                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Save") {
                        viewModel.saveTemplate(
                            name: templateName,
                            cards: selectedCards
                        )
                        dismiss()
                    }
                    .disabled(!isValid)
                }

                ToolbarItem(placement: .navigationBarTrailing) {
                    EditButton()
                }
            }
            .sheet(isPresented: $showingCardPicker) {
                CardPickerView(selectedCards: $selectedCards)
            }
        }
        .task {
            await viewModel.loadTemplate()
            selectedCards = viewModel.cards
        }
    }

    private var isValid: Bool {
        !templateName.trimmingCharacters(in: .whitespaces).isEmpty &&
        !selectedCards.isEmpty
    }
}
```

---

## 6. API & Service Contracts

### 6.1 Manager Protocol Contracts

All managers should conform to protocol-based contracts for testability:

```swift
// CardManaging Protocol
protocol CardManaging {
    func fetchCards() async throws
    func createCard(title: String, promptText: String, placeholderText: String, cardType: Card.CardType) throws -> Card
    func updateCard(_ card: Card, title: String?, promptText: String?, placeholderText: String?, cardType: Card.CardType?) throws
    func deleteCard(_ card: Card) throws
    func duplicateCard(_ card: Card) throws -> Card
    func getCard(by id: UUID) -> Card?
    func seedDefaultCards() throws
}

// TemplateManaging Protocol
protocol TemplateManaging {
    func fetchTemplates() async throws
    func getTemplates(for type: Template.ReflectionType) -> [Template]
    func getActiveTemplate(for type: Template.ReflectionType) -> Template?
    func createTemplate(name: String, reflectionType: Template.ReflectionType, cardOrder: [UUID], setAsActive: Bool) throws -> Template
    func updateTemplate(_ template: Template, name: String?, cardOrder: [UUID]?) throws
    func setActiveTemplate(_ template: Template) throws
    func deleteTemplate(_ template: Template) throws
    func duplicateTemplate(_ template: Template) throws -> Template
    func getCards(for template: Template) -> [Card]
    func seedDefaultTemplates() throws
}

// ReflectionManaging Protocol
protocol ReflectionManaging {
    func fetchReflections() async throws
    func getReflections(for type: Template.ReflectionType) -> [Reflection]
    func getReflection(for date: Date, type: Template.ReflectionType) -> Reflection?
    func createReflection(for date: Date, type: Template.ReflectionType, template: Template?) throws -> Reflection
    func updateReflection(_ reflection: Reflection, responses: [CardResponse]?, tags: [String]?, isDraft: Bool?) throws
    func updateCardResponse(in reflection: Reflection, cardId: UUID, content: String) throws
    func deleteReflection(_ reflection: Reflection) throws
    func getPreviousReflection(before date: Date, type: Template.ReflectionType) -> Reflection?
    func getPreviousReflections(before date: Date, type: Template.ReflectionType, limit: Int) -> [Reflection]
    func getStatistics() -> ReflectionStatistics
}

// SearchManaging Protocol
protocol SearchManaging {
    func search(query: String, filters: SearchFilters) async throws
    func clearSearch()
    func getSuggestions(for query: String) -> [String]
    func clearRecentSearches()
}

// ExportManaging Protocol
protocol ExportManaging {
    func exportReflections(_ reflections: [Reflection], cardManager: CardManager) async throws -> URL
}
```

---

## 7. File Structure

Complete file organization for the project:

```
DailyReflections/
├── DailyReflectionsApp.swift          # App entry point
├── ContentView.swift                   # Root tab view
│
├── Models/
│   ├── Card.swift                      # Card model
│   ├── Template.swift                  # Template model
│   ├── Reflection.swift                # Reflection model
│   ├── AppSettings.swift               # Settings model
│   └── ModelContainer+Extensions.swift # Container setup
│
├── Services/
│   ├── CardManager.swift               # Card CRUD operations
│   ├── TemplateManager.swift           # Template management
│   ├── ReflectionManager.swift         # Reflection management
│   ├── SearchManager.swift             # Search functionality
│   ├── ExportManager.swift             # Export to markdown/zip
│   └── AutoSaveService.swift           # Auto-save functionality
│
├── ViewModels/
│   ├── HomeViewModel.swift             # Home screen logic
│   ├── EditorViewModel.swift           # Editor screen logic
│   ├── TemplateBuilderViewModel.swift  # Template builder logic
│   ├── SearchViewModel.swift           # Search screen logic
│   └── LibraryViewModel.swift          # Library screen logic
│
├── Views/
│   ├── Home/
│   │   ├── HomeView.swift
│   │   ├── ReflectionTypeGrid.swift
│   │   ├── ReflectionRowView.swift
│   │   └── StatisticsView.swift
│   │
│   ├── Editor/
│   │   ├── EditorView.swift
│   │   ├── CardEditorView.swift
│   │   ├── TextEditorCard.swift
│   │   ├── BulletListEditorCard.swift
│   │   ├── NumberedListEditorCard.swift
│   │   ├── ChecklistEditorCard.swift
│   │   ├── AutoSaveStatusView.swift
│   │   └── PreviousReflectionView.swift
│   │
│   ├── Library/
│   │   ├── LibraryView.swift
│   │   ├── CardsLibraryView.swift
│   │   ├── TemplatesLibraryView.swift
│   │   ├── CardDetailView.swift
│   │   └── TemplateDetailView.swift
│   │
│   ├── TemplateBuilder/
│   │   ├── TemplateBuilderView.swift
│   │   ├── CardPickerView.swift
│   │   └── CardRow.swift
│   │
│   ├── Search/
│   │   ├── SearchView.swift
│   │   ├── SearchResultRow.swift
│   │   ├── SearchFiltersView.swift
│   │   └── RecentSearchesView.swift
│   │
│   ├── Settings/
│   │   ├── SettingsView.swift
│   │   ├── ExportView.swift
│   │   └── AboutView.swift
│   │
│   └── Components/
│       ├── EmptyStateView.swift
│       ├── LoadingView.swift
│       └── ErrorView.swift
│
├── Utilities/
│   ├── Extensions/
│   │   ├── Date+Extensions.swift
│   │   ├── String+Extensions.swift
│   │   └── Color+Extensions.swift
│   │
│   ├── Constants.swift                 # App-wide constants
│   └── DefaultContent.swift            # Default cards & templates
│
├── Resources/
│   ├── Assets.xcassets/                # Images, colors, icons
│   └── Localizable.strings             # Localization (future)
│
└── Tests/
    ├── UnitTests/
    │   ├── CardManagerTests.swift
    │   ├── TemplateManagerTests.swift
    │   ├── ReflectionManagerTests.swift
    │   ├── SearchManagerTests.swift
    │   └── ExportManagerTests.swift
    │
    └── UITests/
        ├── HomeViewTests.swift
        ├── EditorViewTests.swift
        └── SearchViewTests.swift
```

---

## 8. Implementation Guidelines

### 8.1 SwiftData Setup

**File**: `DailyReflectionsApp.swift`

```swift
import SwiftUI
import SwiftData

@main
struct DailyReflectionsApp: App {
    var sharedModelContainer: ModelContainer = {
        let schema = Schema([
            Card.self,
            Template.self,
            Reflection.self,
            AppSettings.self
        ])

        let modelConfiguration = ModelConfiguration(
            schema: schema,
            isStoredInMemoryOnly: false,
            cloudKitDatabase: .none // Set to .automatic for iCloud sync (future)
        )

        do {
            let container = try ModelContainer(
                for: schema,
                configurations: [modelConfiguration]
            )

            // Seed default data on first launch
            let context = ModelContext(container)
            let firstLaunchKey = "hasLaunchedBefore"

            if !UserDefaults.standard.bool(forKey: firstLaunchKey) {
                let cardManager = CardManager(modelContext: context)
                let templateManager = TemplateManager(modelContext: context, cardManager: cardManager)

                try cardManager.seedDefaultCards()
                try templateManager.seedDefaultTemplates()

                UserDefaults.standard.set(true, forKey: firstLaunchKey)
            }

            return container
        } catch {
            fatalError("Could not create ModelContainer: \(error)")
        }
    }()

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(sharedModelContainer)
    }
}
```

### 8.2 ContentView (Tab Navigation)

```swift
import SwiftUI

struct ContentView: View {
    @State private var selectedTab = 0

    var body: some View {
        TabView(selection: $selectedTab) {
            HomeView()
                .tabItem {
                    Label("Home", systemImage: "house.fill")
                }
                .tag(0)

            LibraryView()
                .tabItem {
                    Label("Library", systemImage: "books.vertical.fill")
                }
                .tag(1)

            SettingsView()
                .tabItem {
                    Label("Settings", systemImage: "gearshape.fill")
                }
                .tag(2)
        }
    }
}
```

### 8.3 Auto-Save Implementation

**File**: `Services/AutoSaveService.swift`

```swift
import Foundation
import Combine

@Observable
final class AutoSaveService {
    private var timer: Timer?
    private let interval: TimeInterval
    private let saveAction: () async throws -> Void

    var lastSaved: Date?
    var isSaving: Bool = false

    init(interval: TimeInterval = 30, saveAction: @escaping () async throws -> Void) {
        self.interval = interval
        self.saveAction = saveAction
    }

    func start() {
        timer = Timer.scheduledTimer(withTimeInterval: interval, repeats: true) { [weak self] _ in
            Task { @MainActor [weak self] in
                await self?.save()
            }
        }
    }

    func stop() {
        timer?.invalidate()
        timer = nil
    }

    func saveNow() async {
        await save()
    }

    private func save() async {
        guard !isSaving else { return }

        isSaving = true
        defer { isSaving = false }

        do {
            try await saveAction()
            lastSaved = Date()
        } catch {
            print("Auto-save failed: \(error)")
        }
    }
}
```

### 8.4 EditorViewModel with Auto-Save

**File**: `ViewModels/EditorViewModel.swift`

```swift
import SwiftUI
import SwiftData

@Observable
final class EditorViewModel {
    private let reflection: Reflection
    private let modelContext: ModelContext
    private let reflectionManager: ReflectionManager
    private var autoSaveService: AutoSaveService?

    var responses: [CardResponse]
    var lastSaved: Date?
    var isSaving: Bool = false

    init(reflection: Reflection, modelContext: ModelContext, reflectionManager: ReflectionManager) {
        self.reflection = reflection
        self.modelContext = modelContext
        self.reflectionManager = reflectionManager
        self.responses = reflection.responses
    }

    func startAutoSave() async {
        autoSaveService = AutoSaveService(interval: 30) { [weak self] in
            await self?.save()
        }
        autoSaveService?.start()
    }

    func stopAutoSave() {
        autoSaveService?.stop()
    }

    func save() async {
        do {
            try reflectionManager.updateReflection(
                reflection,
                responses: responses,
                tags: nil,
                isDraft: nil
            )
            lastSaved = Date()
        } catch {
            print("Save error: \(error)")
        }
    }

    func markAsComplete() {
        do {
            try reflectionManager.updateReflection(
                reflection,
                responses: responses,
                tags: nil,
                isDraft: false
            )
        } catch {
            print("Error marking as complete: \(error)")
        }
    }

    func getPreviousReflections() -> [Reflection] {
        reflectionManager.getPreviousReflections(
            before: reflection.date,
            type: reflection.reflectionType,
            limit: 10
        )
    }

    func getCardType(for cardId: UUID) -> Card.CardType {
        // Fetch card from card manager and return type
        .text // Placeholder
    }
}
```

---

## 9. Testing Strategy

### 9.1 Unit Tests

**File**: `Tests/UnitTests/CardManagerTests.swift`

```swift
import XCTest
import SwiftData
@testable import DailyReflections

final class CardManagerTests: XCTestCase {
    var modelContext: ModelContext!
    var cardManager: CardManager!

    override func setUp() async throws {
        let schema = Schema([Card.self])
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        let container = try ModelContainer(for: schema, configurations: [config])
        modelContext = ModelContext(container)
        cardManager = CardManager(modelContext: modelContext)
    }

    func testCreateCard() throws {
        let card = try cardManager.createCard(
            title: "Test Card",
            promptText: "Test prompt",
            placeholderText: "Test placeholder",
            cardType: .text
        )

        XCTAssertEqual(card.title, "Test Card")
        XCTAssertEqual(card.promptText, "Test prompt")
        XCTAssertEqual(card.cardType, .text)
    }

    func testCreateInvalidCard() {
        XCTAssertThrowsError(
            try cardManager.createCard(
                title: "",
                promptText: "Test",
                cardType: .text
            )
        )
    }

    func testUpdateCard() throws {
        let card = try cardManager.createCard(
            title: "Original",
            promptText: "Original prompt",
            cardType: .text
        )

        try cardManager.updateCard(card, title: "Updated")

        XCTAssertEqual(card.title, "Updated")
    }

    func testDeleteCard() throws {
        let card = try cardManager.createCard(
            title: "To Delete",
            promptText: "Test",
            cardType: .text
        )

        try cardManager.deleteCard(card)

        let result = cardManager.getCard(by: card.id)
        XCTAssertNil(result)
    }

    func testCannotDeleteCardInUse() async throws {
        // Create card and template
        let card = try cardManager.createCard(
            title: "In Use",
            promptText: "Test",
            cardType: .text
        )

        let templateManager = TemplateManager(modelContext: modelContext, cardManager: cardManager)
        _ = try templateManager.createTemplate(
            name: "Test Template",
            reflectionType: .daily,
            cardOrder: [card.id]
        )

        XCTAssertThrowsError(try cardManager.deleteCard(card))
    }
}
```

### 9.2 Integration Tests

**File**: `Tests/UnitTests/ReflectionWorkflowTests.swift`

```swift
import XCTest
import SwiftData
@testable import DailyReflections

final class ReflectionWorkflowTests: XCTestCase {
    var modelContext: ModelContext!
    var cardManager: CardManager!
    var templateManager: TemplateManager!
    var reflectionManager: ReflectionManager!

    override func setUp() async throws {
        let schema = Schema([Card.self, Template.self, Reflection.self])
        let config = ModelConfiguration(isStoredInMemoryOnly: true)
        let container = try ModelContainer(for: schema, configurations: [config])
        modelContext = ModelContext(container)

        cardManager = CardManager(modelContext: modelContext)
        templateManager = TemplateManager(modelContext: modelContext, cardManager: cardManager)
        reflectionManager = ReflectionManager(modelContext: modelContext, templateManager: templateManager)
    }

    func testCreateReflectionWorkflow() async throws {
        // 1. Create cards
        let card1 = try cardManager.createCard(title: "Card 1", promptText: "Prompt 1", cardType: .text)
        let card2 = try cardManager.createCard(title: "Card 2", promptText: "Prompt 2", cardType: .bulletList)

        // 2. Create template
        let template = try templateManager.createTemplate(
            name: "Test Template",
            reflectionType: .daily,
            cardOrder: [card1.id, card2.id],
            setAsActive: true
        )

        // 3. Create reflection
        let reflection = try reflectionManager.createReflection(
            for: Date(),
            type: .daily
        )

        XCTAssertEqual(reflection.responses.count, 2)
        XCTAssertEqual(reflection.templateId, template.id)
        XCTAssertTrue(reflection.isDraft)
    }

    func testUpdateReflectionContent() async throws {
        // Setup
        let card = try cardManager.createCard(title: "Test", promptText: "Test", cardType: .text)
        _ = try templateManager.createTemplate(
            name: "Test",
            reflectionType: .daily,
            cardOrder: [card.id],
            setAsActive: true
        )
        let reflection = try reflectionManager.createReflection(for: Date(), type: .daily)

        // Update content
        try reflectionManager.updateCardResponse(
            in: reflection,
            cardId: card.id,
            content: "Test content"
        )

        XCTAssertEqual(reflection.responses[0].content, "Test content")
    }

    func testGetPreviousReflection() async throws {
        let card = try cardManager.createCard(title: "Test", promptText: "Test", cardType: .text)
        _ = try templateManager.createTemplate(
            name: "Test",
            reflectionType: .daily,
            cardOrder: [card.id],
            setAsActive: true
        )

        // Create reflections on different dates
        let yesterday = Calendar.current.date(byAdding: .day, value: -1, to: Date())!
        let twoDaysAgo = Calendar.current.date(byAdding: .day, value: -2, to: Date())!

        let reflection1 = try reflectionManager.createReflection(for: twoDaysAgo, type: .daily)
        try reflectionManager.updateReflection(reflection1, isDraft: false)

        let reflection2 = try reflectionManager.createReflection(for: yesterday, type: .daily)
        try reflectionManager.updateReflection(reflection2, isDraft: false)

        // Get previous
        let previous = reflectionManager.getPreviousReflection(before: Date(), type: .daily)

        XCTAssertNotNil(previous)
        XCTAssertEqual(previous?.id, reflection2.id)
    }
}
```

### 9.3 UI Tests

**File**: `Tests/UITests/EditorViewTests.swift`

```swift
import XCTest

final class EditorViewUITests: XCTestCase {
    let app = XCUIApplication()

    override func setUpWithError() throws {
        continueAfterFailure = false
        app.launch()
    }

    func testCreateDailyReflection() throws {
        // Tap Daily reflection button
        app.buttons["Daily"].tap()

        // Wait for editor to appear
        let editor = app.scrollViews.firstMatch
        XCTAssertTrue(editor.waitForExistence(timeout: 2))

        // Find first text field and enter content
        let textField = editor.textViews.firstMatch
        textField.tap()
        textField.typeText("This is my test reflection")

        // Verify auto-save indicator
        let autoSaveStatus = app.staticTexts.containing(NSPredicate(format: "label CONTAINS 'Saved'")).firstMatch
        XCTAssertTrue(autoSaveStatus.waitForExistence(timeout: 35)) // Wait for auto-save

        // Tap complete button
        app.navigationBars.buttons["checkmark"].tap()

        // Verify returned to home
        XCTAssertTrue(app.staticTexts["Daily Reflections"].exists)
    }

    func testViewPreviousReflection() throws {
        // Create first reflection
        testCreateDailyReflection()

        // Create second reflection
        app.buttons["Daily"].tap()

        // Tap previous button
        app.navigationBars.buttons["Previous"].tap()

        // Verify previous reflection sheet appears
        let previousSheet = app.navigationBars["Previous Reflection"]
        XCTAssertTrue(previousSheet.waitForExistence(timeout: 2))

        // Close sheet
        app.buttons["Done"].tap()
    }

    func testSearchReflections() throws {
        // Open search
        app.buttons["Search"].tap()

        // Enter search query
        let searchField = app.textFields["Search reflections..."]
        searchField.tap()
        searchField.typeText("test reflection")

        // Submit search
        app.keyboards.buttons["Search"].tap()

        // Verify results appear
        let results = app.scrollViews.firstMatch
        XCTAssertTrue(results.waitForExistence(timeout: 2))
    }
}
```

---

## 10. Performance Requirements

### 10.1 Benchmarks

| Operation | Target | Maximum |
|-----------|--------|---------|
| App Launch (cold) | < 1.5s | < 3s |
| App Launch (warm) | < 0.5s | < 1s |
| Create Reflection | < 0.2s | < 0.5s |
| Save Reflection | < 0.1s | < 0.3s |
| Search (< 100 reflections) | < 0.3s | < 0.5s |
| Search (> 1000 reflections) | < 1s | < 2s |
| Export (100 reflections) | < 5s | < 10s |
| Export (1000 reflections) | < 30s | < 60s |

### 10.2 Optimization Strategies

**Lazy Loading**:
```swift
// Use LazyVStack for long lists
LazyVStack {
    ForEach(reflections) { reflection in
        ReflectionRowView(reflection: reflection)
    }
}
```

**Pagination**:
```swift
// Fetch reflections in batches
let descriptor = FetchDescriptor<Reflection>(
    sortBy: [SortDescriptor(\.date, order: .reverse)]
)
descriptor.fetchLimit = 20 // Load 20 at a time
```

**Background Processing**:
```swift
// Run export on background thread
Task.detached(priority: .userInitiated) {
    let exportURL = try await exportManager.exportReflections(reflections)
    await MainActor.run {
        // Update UI
    }
}
```

**Indexing**:
```swift
// Add indexes to frequently queried fields
@Model
final class Reflection {
    @Attribute(.unique) var id: UUID
    @Attribute(.indexed) var date: Date
    @Attribute(.indexed) var reflectionType: Template.ReflectionType
    @Attribute(.indexed) var isDraft: Bool
    // ...
}
```

---

## 11. Security & Privacy

### 11.1 Data Privacy

- **Local-First**: All data stored locally on device
- **No Analytics**: No tracking or analytics by default
- **No Cloud**: Optional iCloud sync (future feature)
- **Encryption**: Use iOS data protection for encryption at rest

### 11.2 App Privacy Manifest

**File**: `PrivacyInfo.xcprivacy`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>NSPrivacyTracking</key>
    <false/>
    <key>NSPrivacyTrackingDomains</key>
    <array/>
    <key>NSPrivacyCollectedDataTypes</key>
    <array/>
    <key>NSPrivacyAccessedAPITypes</key>
    <array>
        <dict>
            <key>NSPrivacyAccessedAPIType</key>
            <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
            <key>NSPrivacyAccessedAPITypeReasons</key>
            <array>
                <string>C617.1</string>
            </array>
        </dict>
    </array>
</dict>
</plist>
```

### 11.3 Data Protection

```swift
// Enable data protection for SwiftData store
let modelConfiguration = ModelConfiguration(
    schema: schema,
    isStoredInMemoryOnly: false,
    allowsSave: true,
    groupContainer: .none,
    cloudKitDatabase: .none
)

// Files created during export should use encryption
let fileAttributes: [FileAttributeKey: Any] = [
    .protectionKey: FileProtectionType.completeUntilFirstUserAuthentication
]
try FileManager.default.setAttributes(fileAttributes, ofItemAtPath: fileURL.path)
```

---

## 12. Error Handling

### 12.1 Error Types

All errors should conform to `LocalizedError` for user-friendly messages:

```swift
enum AppError: LocalizedError {
    case dataLoadFailed
    case saveFailed(Error)
    case exportFailed(Error)
    case invalidInput(String)
    case notFound(String)

    var errorDescription: String? {
        switch self {
        case .dataLoadFailed:
            return "Failed to load data. Please restart the app."
        case .saveFailed(let error):
            return "Save failed: \(error.localizedDescription)"
        case .exportFailed(let error):
            return "Export failed: \(error.localizedDescription)"
        case .invalidInput(let message):
            return message
        case .notFound(let item):
            return "\(item) not found."
        }
    }
}
```

### 12.2 Error Display

**Global Error Handler**:
```swift
struct ErrorAlert: ViewModifier {
    @Binding var error: Error?

    func body(content: Content) -> some View {
        content
            .alert(
                "Error",
                isPresented: .constant(error != nil),
                presenting: error
            ) { _ in
                Button("OK") {
                    error = nil
                }
            } message: { error in
                Text(error.localizedDescription)
            }
    }
}

extension View {
    func errorAlert(_ error: Binding<Error?>) -> some View {
        modifier(ErrorAlert(error: error))
    }
}
```

**Usage**:
```swift
struct HomeView: View {
    @State private var viewModel: HomeViewModel
    @State private var error: Error?

    var body: some View {
        // View content
        .errorAlert($viewModel.error)
    }
}
```

### 12.3 Graceful Degradation

```swift
// If search fails, show cached results
func search(query: String) async {
    do {
        searchResults = try await performSearch(query)
    } catch {
        // Fall back to showing all reflections
        searchResults = allReflections.filter { reflection in
            reflection.allContent.localizedCaseInsensitiveContains(query)
        }
    }
}
```

---

## 13. Accessibility

### 13.1 Dynamic Type Support

All text should support Dynamic Type:

```swift
Text("Reflection Title")
    .font(.title2) // System font automatically supports Dynamic Type

// For custom fonts
Text("Custom Text")
    .font(.custom("CustomFont", size: 17, relativeTo: .body))
```

### 13.2 VoiceOver Support

```swift
// Accessibility labels
Button {
    createReflection(.daily)
} label: {
    Image(systemName: "sun.max.fill")
}
.accessibilityLabel("Create Daily Reflection")
.accessibilityHint("Opens editor to write a new daily reflection")

// Accessibility values for status
Text("Auto-saved")
    .accessibilityValue("Last saved \(lastSaved.formatted(.relative(presentation: .named)))")

// Group related elements
VStack {
    Text("Daily Gratitude")
    Text("What are you grateful for?")
    TextField("Response", text: $response)
}
.accessibilityElement(children: .combine)
.accessibilityLabel("Daily Gratitude card. What are you grateful for?")
```

### 13.3 Color Contrast

```swift
// Use semantic colors that adapt to light/dark mode
Color.primary
Color.secondary
Color.accentColor

// Ensure sufficient contrast
.foregroundStyle(.primary) // Against background
.foregroundStyle(.secondary) // Against primary

// Custom colors should have variants
extension Color {
    static let dailyReflectionOrange = Color("DailyOrange")
    // Assets.xcassets/DailyOrange.colorset has Light/Dark variants
}
```

### 13.4 Keyboard Navigation

```swift
// Tab order for keyboard navigation
TextField("Template Name", text: $name)
    .focusable()

Button("Save") { }
    .keyboardShortcut(.defaultAction)

Button("Cancel") { }
    .keyboardShortcut(.cancelAction)
```

---

## 14. Implementation Checklist

### Phase 1: Foundation ✓
- [ ] Create Xcode project with SwiftUI + SwiftData
- [ ] Set up data models (Card, Template, Reflection)
- [ ] Create ModelContainer and seed logic
- [ ] Implement basic navigation structure (TabView)
- [ ] Create CardManager with CRUD operations
- [ ] Write unit tests for CardManager

### Phase 2: Template System ✓
- [ ] Implement TemplateManager
- [ ] Create TemplateBuilderView UI
- [ ] Add drag-and-drop card ordering
- [ ] Implement template activation logic
- [ ] Create default templates
- [ ] Write unit tests for TemplateManager

### Phase 3: Reflection Editor ✓
- [ ] Implement ReflectionManager
- [ ] Create EditorView with card-based layout
- [ ] Build different card type editors (text, bullet, numbered, checklist)
- [ ] Implement auto-save functionality
- [ ] Add draft/complete status management
- [ ] Write unit tests for ReflectionManager

### Phase 4: Previous Reflection Viewer ✓
- [ ] Create PreviousReflectionView
- [ ] Implement navigation between previous entries
- [ ] Add swipe gestures (iPhone)
- [ ] Create side-by-side view (iPad)
- [ ] Optimize fetching previous reflections

### Phase 5: Search & Discovery ✓
- [ ] Implement SearchManager
- [ ] Create SearchView UI
- [ ] Add search filters
- [ ] Implement recent searches
- [ ] Add search suggestions
- [ ] Write unit tests for SearchManager

### Phase 6: Export Functionality ✓
- [ ] Implement ExportManager
- [ ] Create markdown formatter
- [ ] Add ZIP archive creation
- [ ] Implement progress tracking
- [ ] Add share sheet integration
- [ ] Test with large datasets

### Phase 7: Polish & Testing ✓
- [ ] Refine UI/UX
- [ ] Implement dark mode support
- [ ] Add accessibility features
- [ ] Optimize performance
- [ ] Fix bugs
- [ ] Create app icon
- [ ] Write UI tests

---

## 15. Future Enhancements

### Version 2.0 Features
- iCloud sync across devices
- Photo/image attachments to cards
- Voice-to-text dictation
- Rich text formatting (bold, italic, links)
- Custom themes and colors
- Reflection templates marketplace

### Version 3.0 Features
- Statistics dashboard with charts
- Streak tracking and gamification
- Reminder notifications
- Widget for quick reflection
- AI-powered insights and suggestions
- Multi-language support

---

## Conclusion

This technical specification provides a complete blueprint for building the Daily Reflections iOS app. Every module, component, and feature has been detailed with code examples, architecture decisions, and implementation guidelines.

**Key Takeaways**:
1. **Modular Architecture**: Each component is independent and testable
2. **Scalable Design**: Can handle thousands of reflections efficiently
3. **User-Centric**: Focuses on simplicity and ease of use
4. **Data Ownership**: Full export capabilities ensure user control
5. **Future-Proof**: Built with extensibility in mind

Any agentic coding LLM can use this specification to:
- Understand the complete system architecture
- Implement individual modules independently
- Write appropriate tests for each component
- Track progress through the implementation checklist
- Maintain code quality and consistency

---

**Document Version**: 1.0
**Last Updated**: 2026-01-09
**Status**: Ready for Implementation
