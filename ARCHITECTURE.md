# Spaced-Repetition Vocabulary API Architecture

## 1. System Overview
A headless REST API designed to manage language vocabulary decks and calculate optimal review intervals using a spaced-repetition algorithm (SM-2 variant). The system enforces strict tenant isolation, ensuring users can only interact with their authenticated resources.

## 2. Technology Stack
* Java 21
* Spring Boot 3.x
* Spring Security & JWT
* Spring Data JPA / Hibernate
* PostgreSQL 15
* Docker & Docker Compose

## 3. Database Schema

### Users Table
* `id` (UUID, Primary Key)
* `email` (String, Unique, Not Null)
* `password_hash` (String, Not Null)
* `created_at` (Timestamp)
* `updated_at` (Timestamp)

### Decks Table
* `id` (UUID, Primary Key)
* `user_id` (UUID, Foreign Key -> Users)
* `target_language` (String, Not Null)
* `name` (String, Not Null)
* `created_at` (Timestamp)

### Flashcards Table
* `id` (UUID, Primary Key)
* `deck_id` (UUID, Foreign Key -> Decks)
* `front_text` (String, Not Null)
* `back_text` (String, Not Null)
* `created_at` (Timestamp)

### Reviews Table
* `id` (UUID, Primary Key)
* `flashcard_id` (UUID, Foreign Key -> Flashcards, Unique)
* `next_review_at` (Timestamp, Not Null)
* `interval_days` (Integer, Not Null)
* `ease_factor` (Double, Not Null)
* `repetitions` (Integer, Not Null)

## 4. Core API Endpoints

### Authentication
* `POST /api/v1/auth/register`
* `POST /api/v1/auth/login`

### Decks
* `POST /api/v1/decks`
* `GET /api/v1/decks`
* `GET /api/v1/decks/{id}`
* `DELETE /api/v1/decks/{id}`

### Flashcards
* `POST /api/v1/decks/{deckId}/cards`
* `GET /api/v1/decks/{deckId}/cards`
* `DELETE /api/v1/cards/{id}`

### Study & Review
* `GET /api/v1/reviews/due?deckId={deckId}`
* `POST /api/v1/reviews/{cardId}`

## 5. Security & Infrastructure
* Passwords hashed via BCrypt.
* API routes secured via stateless JSON Web Tokens (JWT).
* Database connections enforced via parameterized queries.
* Application containerized via multi-stage Dockerfile to minimize attack surface.