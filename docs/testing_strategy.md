# Testing Strategy Guide

## Testing Philosophy

### Test Pyramid
```
           /\
          /  \
         / UI \
        /______\
       /        \
      /Integration\
     /_____________\
    /               \
   /   Unit Tests    \
  /__________________\
```

**Ratios (approximate):**
- **70% Unit Tests** - Fast, isolated, focused
- **20% Integration Tests** - Component interactions  
- **10% E2E Tests** - Full user workflows

## Python Testing with pytest

### Setup
```bash
# Install testing dependencies with uv
uv add --dev pytest pytest-cov pytest-mock pytest-asyncio

# Optional but recommended
uv add --dev pytest-xdist  # parallel testing
uv add --dev pytest-clarity  # better error output
```

### Directory Structure
```
project/
├── src/
│   └── myproject/
│       ├── __init__.py
│       ├── models.py
│       └── services.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── unit/
│   │   ├── test_models.py
│   │   └── test_services.py
│   ├── integration/
│   │   └── test_api.py
│   └── e2e/
│       └── test_workflows.py
└── pytest.ini
```

### Configuration Files
```ini
# pytest.ini
[tool:pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = 
    --strict-markers
    --strict-config
    --cov=src
    --cov-report=term-missing
    --cov-report=html
    --cov-fail-under=80
markers =
    unit: Unit tests
    integration: Integration tests
    e2e: End-to-end tests
    slow: Slow running tests
```

### Basic Test Examples
```python
# tests/unit/test_calculator.py
import pytest
from src.calculator import Calculator

class TestCalculator:
    def test_add_positive_numbers(self):
        calc = Calculator()
        result = calc.add(2, 3)
        assert result == 5
    
    def test_divide_by_zero_raises_error(self):
        calc = Calculator()
        with pytest.raises(ValueError, match="Cannot divide by zero"):
            calc.divide(10, 0)

# Parameterized tests
@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0),
])
def test_add_various_inputs(a, b, expected):
    calc = Calculator()
    assert calc.add(a, b) == expected
```

### Fixtures and Mocking
```python
# tests/conftest.py
import pytest
from unittest.mock import Mock

@pytest.fixture
def sample_user():
    return {
        "id": 1,
        "name": "John Doe",
        "email": "john@example.com"
    }

@pytest.fixture
def mock_database():
    return Mock()

# tests/unit/test_user_service.py
def test_get_user_by_id(mock_database, sample_user):
    mock_database.get_user.return_value = sample_user
    
    service = UserService(mock_database)
    user = service.get_user(1)
    
    assert user["name"] == "John Doe"
    mock_database.get_user.assert_called_once_with(1)
```

## JavaScript/React Testing

### Setup (Vitest + React Testing Library)
```bash
# Install with pnpm
pnpm add -D vitest @testing-library/react @testing-library/jest-dom jsdom

# For user interactions
pnpm add -D @testing-library/user-event
```

### Configuration
```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      threshold: {
        global: {
          branches: 80,
          functions: 80,
          lines: 80,
          statements: 80
        }
      }
    }
  },
})
```

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom'
```

### React Component Testing
```typescript
// src/components/Button.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Button } from './Button'

describe('Button Component', () => {
  test('renders with correct text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByRole('button', { name: /click me/i })).toBeInTheDocument()
  })

  test('calls onClick handler when clicked', async () => {
    const handleClick = vi.fn()
    const user = userEvent.setup()
    
    render(<Button onClick={handleClick}>Click me</Button>)
    await user.click(screen.getByRole('button'))
    
    expect(handleClick).toHaveBeenCalledOnce()
  })

  test('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })
})
```

### Custom Hooks Testing
```typescript
// src/hooks/useCounter.test.ts
import { renderHook, act } from '@testing-library/react'
import { useCounter } from './useCounter'

describe('useCounter', () => {
  test('should initialize with default value', () => {
    const { result } = renderHook(() => useCounter())
    expect(result.current.count).toBe(0)
  })

  test('should increment count', () => {
    const { result } = renderHook(() => useCounter())
    
    act(() => {
      result.current.increment()
    })
    
    expect(result.current.count).toBe(1)
  })
})
```

## Integration Testing

### API Integration Tests (Python)
```python
# tests/integration/test_api.py
import pytest
from fastapi.testclient import TestClient
from src.main import app

@pytest.fixture
def client():
    return TestClient(app)

@pytest.fixture
def test_user_data():
    return {
        "name": "John Doe",
        "email": "john@example.com"
    }

def test_create_user_endpoint(client, test_user_data):
    response = client.post("/users", json=test_user_data)
    
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == test_user_data["name"]
    assert "id" in data
```

### Database Integration Tests
```python
# tests/integration/test_database.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from src.database import Base
from src.models import User

@pytest.fixture
def db_session():
    engine = create_engine("sqlite:///:memory:")
    Base.metadata.create_all(engine)
    SessionLocal = sessionmaker(bind=engine)
    session = SessionLocal()
    yield session
    session.close()

def test_user_crud_operations(db_session):
    # Create
    user = User(name="John Doe", email="john@example.com")
    db_session.add(user)
    db_session.commit()
    
    # Read
    saved_user = db_session.query(User).filter_by(email="john@example.com").first()
    assert saved_user.name == "John Doe"
    
    # Update
    saved_user.name = "Jane Doe"
    db_session.commit()
    
    # Delete
    db_session.delete(saved_user)
    db_session.commit()
    assert db_session.query(User).count() == 0
```

## End-to-End Testing

### Playwright (Recommended for 2025)
```bash
# Install Playwright
pnpm add -D @playwright/test
npx playwright install
```

```typescript
// tests/e2e/user-flow.spec.ts
import { test, expect } from '@playwright/test'

test('user can sign up and log in', async ({ page }) => {
  // Navigate to sign up page
  await page.goto('/signup')
  
  // Fill out form
  await page.fill('[data-testid="email"]', 'test@example.com')
  await page.fill('[data-testid="password"]', 'password123')
  await page.click('[data-testid="signup-button"]')
  
  // Verify redirect to dashboard
  await expect(page).toHaveURL('/dashboard')
  await expect(page.locator('[data-testid="welcome-message"]')).toBeVisible()
  
  // Log out
  await page.click('[data-testid="logout-button"]')
  await expect(page).toHaveURL('/login')
})
```

## Testing Commands

### Python
```bash
# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov=src --cov-report=html

# Run specific test file
uv run pytest tests/unit/test_models.py

# Run tests with specific marker
uv run pytest -m unit

# Run tests in parallel
uv run pytest -n auto

# Run tests with verbose output
uv run pytest -v

# Watch mode (with pytest-watch)
uv run ptw
```

### JavaScript/React
```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test --coverage

# Run specific test file
pnpm test Button.test.tsx

# Watch mode
pnpm test --watch

# Run in UI mode (Vitest)
pnpm test --ui

# Run E2E tests
pnpm test:e2e
```

## Test-Driven Development (TDD)

### Red-Green-Refactor Cycle
1. **Red**: Write a failing test
2. **Green**: Write minimal code to make it pass
3. **Refactor**: Improve code while keeping tests green

### Example TDD Session
```python
# 1. RED - Write failing test
def test_user_can_be_created_with_email():
    user = User(email="test@example.com")
    assert user.email == "test@example.com"
    # This will fail because User class doesn't exist

# 2. GREEN - Write minimal implementation
class User:
    def __init__(self, email):
        self.email = email

# 3. REFACTOR - Improve while keeping tests green
class User:
    def __init__(self, email: str):
        if not email or "@" not in email:
            raise ValueError("Invalid email")
        self.email = email
```

## Best Practices

### General
- **Write tests first** (TDD) when possible
- **Test behavior, not implementation**
- **Keep tests independent** of each other
- **Use descriptive test names**
- **Arrange-Act-Assert** pattern
- **One assertion per test** (when possible)

### Performance
- **Use fixtures** for expensive setup
- **Mock external dependencies**
- **Run unit tests frequently**
- **Run integration/E2E tests in CI**

### Maintenance
- **Update tests when requirements change**
- **Delete obsolete tests**
- **Keep test code as clean as production code**
- **Review test coverage regularly**

### CI/CD Integration
```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.12'
      - name: Install uv
        run: curl -LsSf https://astral.sh/uv/install.sh | sh
      - name: Install dependencies
        run: uv sync
      - name: Run tests
        run: uv run pytest --cov=src --cov-report=xml
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```