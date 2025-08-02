# Modern Stack Patterns (2025)

## Overview
Current best practices and patterns for modern development stacks, updated for 2025 standards.

## Python Stack Patterns

### Modern Python Setup (2025)
```python
# pyproject.toml - Modern Python project configuration
[project]
name = "my-project"
version = "0.1.0"
description = "Modern Python project"
authors = [{name = "Your Name", email = "you@example.com"}]
dependencies = [
    "fastapi>=0.104.0",
    "uvicorn[standard]>=0.24.0",
    "pydantic>=2.5.0",
    "httpx>=0.25.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.21.0",
    "black>=23.10.0",
    "ruff>=0.1.0",
    "mypy>=1.7.0",
]

[tool.ruff]
line-length = 88
target-version = "py312"

[tool.black]
line-length = 88
target-version = ['py312']

[tool.mypy]
python_version = "3.12"
strict = true
```

### FastAPI Pattern (Recommended 2025)
```python
# main.py - Modern FastAPI structure
from fastapi import FastAPI, HTTPException, Depends
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import List, Optional
import uvicorn

app = FastAPI(
    title="My API",
    description="Modern FastAPI application",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Configure appropriately for production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Pydantic models
class UserCreate(BaseModel):
    name: str
    email: str

class User(BaseModel):
    id: int
    name: str
    email: str

# Dependency injection
async def get_database():
    # Database connection logic
    yield database

# Routes
@app.get("/")
async def root():
    return {"message": "Hello World"}

@app.get("/users", response_model=List[User])
async def get_users(db = Depends(get_database)):
    return await db.fetch_all("SELECT * FROM users")

@app.post("/users", response_model=User)
async def create_user(user: UserCreate, db = Depends(get_database)):
    # Create user logic
    pass

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Node.js/React Stack Patterns

### Modern React Setup (2025)
```typescript
// vite.config.ts - Modern build tool
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    host: true
  },
  build: {
    target: 'es2022',
    outDir: 'dist'
  },
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts']
  }
})
```

```json
// package.json - Modern dependencies
{
  "name": "modern-react-app",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "react-router-dom": "^6.18.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@typescript-eslint/eslint-plugin": "^7.0.0",
    "@typescript-eslint/parser": "^7.0.0",
    "@vitejs/plugin-react": "^4.3.0",
    "eslint": "^8.57.0",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.7",
    "typescript": "^5.3.0",
    "vite": "^5.0.0",
    "vitest": "^1.0.0"
  }
}
```

### React Component Patterns (2025)
```typescript
// Modern React component with hooks
import { useState, useEffect, useCallback } from 'react'
import { useRouter } from 'react-router-dom'

interface User {
  id: number
  name: string
  email: string
}

interface UserListProps {
  initialUsers?: User[]
}

export function UserList({ initialUsers = [] }: UserListProps) {
  const [users, setUsers] = useState<User[]>(initialUsers)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)
  const router = useRouter()

  const fetchUsers = useCallback(async () => {
    setLoading(true)
    setError(null)
    
    try {
      const response = await fetch('/api/users')
      if (!response.ok) throw new Error('Failed to fetch users')
      
      const userData = await response.json()
      setUsers(userData)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
    } finally {
      setLoading(false)
    }
  }, [])

  useEffect(() => {
    if (initialUsers.length === 0) {
      fetchUsers()
    }
  }, [fetchUsers, initialUsers.length])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>

  return (
    <div className="user-list">
      {users.map(user => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>{user.email}</p>
          <button onClick={() => router.push(`/users/${user.id}`)}>
            View Details
          </button>
        </div>
      ))}
    </div>
  )
}
```

## Testing Patterns (2025)

### Python Testing with pytest
```python
# test_api.py - Modern pytest patterns
import pytest
import httpx
from fastapi.testclient import TestClient
from unittest.mock import AsyncMock, patch

from main import app

@pytest.fixture
def client():
    return TestClient(app)

@pytest.fixture
def mock_database():
    return AsyncMock()

class TestUserAPI:
    def test_get_users_success(self, client, mock_database):
        with patch('main.get_database', return_value=mock_database):
            mock_database.fetch_all.return_value = [
                {"id": 1, "name": "John", "email": "john@example.com"}
            ]
            
            response = client.get("/users")
            
            assert response.status_code == 200
            data = response.json()
            assert len(data) == 1
            assert data[0]["name"] == "John"

    @pytest.mark.parametrize("name,email,expected_status", [
        ("John Doe", "john@example.com", 201),
        ("", "john@example.com", 422),  # Invalid name
        ("John Doe", "invalid-email", 422),  # Invalid email
    ])
    def test_create_user_validation(self, client, name, email, expected_status):
        response = client.post("/users", json={"name": name, "email": email})
        assert response.status_code == expected_status
```

### React Testing with Vitest
```typescript
// UserList.test.tsx - Modern React testing
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { vi } from 'vitest'
import { BrowserRouter } from 'react-router-dom'
import { UserList } from './UserList'

// Mock fetch
global.fetch = vi.fn()

const renderWithRouter = (component: React.ReactElement) => {
  return render(
    <BrowserRouter>
      {component}
    </BrowserRouter>
  )
}

describe('UserList', () => {
  beforeEach(() => {
    vi.resetAllMocks()
  })

  test('renders initial users', () => {
    const users = [
      { id: 1, name: 'John Doe', email: 'john@example.com' }
    ]
    
    renderWithRouter(<UserList initialUsers={users} />)
    
    expect(screen.getByText('John Doe')).toBeInTheDocument()
    expect(screen.getByText('john@example.com')).toBeInTheDocument()
  })

  test('fetches users when no initial users provided', async () => {
    const mockUsers = [
      { id: 1, name: 'Jane Doe', email: 'jane@example.com' }
    ]
    
    vi.mocked(fetch).mockResolvedValueOnce({
      ok: true,
      json: async () => mockUsers,
    } as Response)

    renderWithRouter(<UserList />)
    
    await waitFor(() => {
      expect(screen.getByText('Jane Doe')).toBeInTheDocument()
    })
    
    expect(fetch).toHaveBeenCalledWith('/api/users')
  })

  test('handles fetch error', async () => {
    vi.mocked(fetch).mockRejectedValueOnce(new Error('Network error'))

    renderWithRouter(<UserList />)
    
    await waitFor(() => {
      expect(screen.getByText(/Error: Network error/)).toBeInTheDocument()
    })
  })
})
```

## Database Patterns (2025)

### SQLAlchemy 2.0 Pattern
```python
# models.py - Modern SQLAlchemy
from sqlalchemy import String, Integer
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True)

# database.py - Modern async database setup
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlalchemy.ext.asyncio import AsyncSession

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost/db"

engine = create_async_engine(DATABASE_URL)
async_session_maker = async_sessionmaker(engine, expire_on_commit=False)

async def get_session() -> AsyncSession:
    async with async_session_maker() as session:
        yield session
```

### Prisma Pattern (Node.js)
```typescript
// schema.prisma - Modern Prisma setup
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
  posts Post[]
  
  @@map("users")
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  content  String?
  authorId Int
  author   User   @relation(fields: [authorId], references: [id])
  
  @@map("posts")
}
```

## Security Patterns (2025)

### Environment Variables
```bash
# .env.example - Document required variables
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname

# API Keys (never commit actual values)
JWT_SECRET=your-super-secret-jwt-key
API_KEY_EXTERNAL_SERVICE=your-api-key

# Application Settings
NODE_ENV=development
LOG_LEVEL=info
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

### JWT Authentication Pattern
```python
# auth.py - Modern JWT implementation
from datetime import datetime, timedelta
from jose import JWTError, jwt
from passlib.context import CryptContext
from fastapi import HTTPException, status

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def create_access_token(data: dict, expires_delta: timedelta | None = None):
    to_encode = data.copy()
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=15)
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)
```

## Performance Patterns

### Caching Strategy
```python
# Redis caching pattern
import redis
import json
from functools import wraps

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def cache_result(expiration: int = 300):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            cache_key = f"{func.__name__}:{hash(str(args) + str(kwargs))}"
            
            # Try to get from cache
            cached = redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Execute function and cache result
            result = await func(*args, **kwargs)
            redis_client.setex(cache_key, expiration, json.dumps(result))
            return result
        return wrapper
    return decorator

@cache_result(expiration=600)
async def get_user_data(user_id: int):
    # Expensive database operation
    return await db.fetch_user(user_id)
```

## Related Resources
- [Package Manager Guide](../../docs/package_manager.md) - Setup instructions
- [Testing Strategy](../../docs/testing_strategy.md) - Comprehensive testing approaches
- [API Examples](../api-examples/) - Specific API integration patterns
- [Troubleshooting](../troubleshooting/) - Common issues and solutions