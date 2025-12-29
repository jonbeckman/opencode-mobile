# AGENTS.md

This file provides guidance for agentic coding tools working in this repository.

## Build & Development Commands

### Running the App
- `pnpm start` - Start Expo development server
- `pnpm android` - Run on Android emulator/device
- `pnpm ios` - Run on iOS simulator
- `pnpm web` - Run in web browser

### Type Checking
- `pnpm tsc --noEmit` - Run TypeScript type checking (no build output)

### Testing
No test framework is currently configured. When adding tests, set up Jest or Vitest following Expo patterns.

## Code Style Guidelines

### File Organization
```
src/
├── components/     # Reusable UI components (PascalCase.tsx)
├── hooks/          # Custom React hooks (camelCase.ts)
├── providers/      # Context providers (camelCase.tsx)
├── screens/        # Screen components (PascalCase.tsx)
└── theme/          # Design tokens and styles
```

### Imports
```typescript
// 1. React and React Native
import React, { useState, useCallback } from 'react';
import { View, Text, StyleSheet } from 'react-native';

// 2. Third-party libraries
import { SafeAreaProvider } from 'react-native-safe-area-context';

// 3. Internal imports (relative paths)
import { Icon } from '../components/Icon';
import { useTheme } from '../hooks/useTheme';
import { spacing, typography } from '../theme';
```

### TypeScript
- Strict mode is enabled in tsconfig.json
- Use `interface` for object shapes with properties
- Use `type` for unions, primitive types, and utility types
- Export reusable types from provider files
- Define prop interfaces before component declarations

```typescript
// Props interface
interface GlassCardProps {
  children: React.ReactNode;
  style?: ViewStyle;
  intensity?: number;
}

// Type unions
type IconName = 'chevron-left' | 'chevron-right' | 'settings';

// Exported types from providers
export type { Session, Message, MessagePart } from '../providers/OpenCodeProvider';
```

### Naming Conventions
- **Components**: PascalCase - `GlassCard`, `ChatScreen`
- **Hooks**: camelCase with `use` prefix - `useTheme`, `useOpenCode`
- **Functions**: camelCase - `connect`, `handleSend`
- **Constants**: camelCase - `iconMap`, `colors`, `spacing`
- **Type Interfaces**: PascalCase - `Session`, `MessageWithParts`
- **File names**:
  - Components/Screens: `PascalCase.tsx`
  - Hooks/Providers: `camelCase.ts` or `camelCase.tsx`

### Component Structure
```typescript
// 1. Imports
import React from 'react';
import { View, StyleSheet } from 'react-native';
import { useTheme } from '../hooks/useTheme';

// 2. Type definitions
interface Props {
  title: string;
}

// 3. Helper functions (before main component)
function helperFunction(value: string) {
  return value.trim();
}

// 4. Main component
export function MyComponent({ title }: Props) {
  const { theme, colors: c } = useTheme();
  
  return <View style={theme.container} />;
}

// 5. Styles (at bottom, outside component)
const styles = StyleSheet.create({
  container: {
    padding: 16,
  },
});
```

### Using the Theme System
Always use the theme system instead of hardcoded values:

```typescript
const { theme, colors: c, isDark } = useTheme();

// Use theme styles
<View style={theme.container} />
<Text style={theme.title}>Title</Text>

// Use theme colors
<View style={{ backgroundColor: c.bg }} />
<Text style={{ color: c.text }}>Text</Text>

// Use spacing/typography constants
<View style={{ padding: spacing.lg }} />
<Text style={typography.body}>Body text</Text>
```

### Error Handling
- Use try-catch for async operations
- Store error messages in state
- Display user-friendly error messages

```typescript
const [error, setError] = useState<string | null>(null);

const handleAction = async () => {
  try {
    await someAsyncOperation();
  } catch (err) {
    setError((err as Error).message);
    console.error('Operation failed:', err);
  }
};
```

### State Management
- Use useState for local component state
- Use useCallback for event handlers to prevent unnecessary re-renders
- Use useMemo for expensive computations
- Use useRef for mutable values that don't trigger re-renders

```typescript
const [loading, setLoading] = useState(false);
const inputRef = useRef<TextInput>(null);

const handlePress = useCallback(async () => {
  setLoading(true);
  try {
    await fetch();
  } finally {
    setLoading(false);
  }
}, [fetch]);

const expensiveValue = useMemo(() => compute(), [data]);
```

### React Native Patterns
- Use `StyleSheet.create` for performance
- Platform-specific code with `Platform.select({ ios: ..., android: ... })`
- Use `useSafeAreaInsets` for safe area handling
- Proper cleanup in useEffect (remove listeners, abort controllers)

```typescript
useEffect(() => {
  const subscription = Keyboard.addListener('keyboardDidShow', handler);
  return () => subscription.remove();
}, [handler]);
```

### Icon Usage
Use the centralized Icon component from lucide-react-native:

```typescript
import { Icon } from '../components/Icon';

<Icon name="chevron-left" size={24} color={c.text} />
```

Available icons are defined in src/components/Icon.tsx. Add new icon names there when needed.

### Performance
- Wrap list items in `React.memo` when appropriate
- Use `keyExtractor` for FlatList
- Avoid inline object/array creation in render (use useMemo or move outside)
- Use `keyboardShouldPersistTaps="handled"` for lists with inputs

### Styling Conventions
- Define styles at component bottom
- Use spacing/radius/typography constants from theme
- Group related styles together with comments
- Use descriptive style names

```typescript
const styles = StyleSheet.create({
  // Container
  container: {
    flex: 1,
  },
  
  // Header
  header: {
    flexDirection: 'row',
    alignItems: 'center',
  },
});
```

## Architecture Patterns

### Providers
- Context providers should be in `src/providers/`
- Export types for context value and props
- Provide both state and actions
- Initialize client refs with useRef

### Screens
- Screen components in `src/screens/`
- Pass data through props from route
- Use callbacks for parent updates
- Handle loading/error states appropriately

### Navigation
- Using Expo Router with file-based routing
- Routes defined in `app/` directory
- Use `useRouter` for programmatic navigation
- Use `useSegments` for route-based auth checks

## Notes
- No ESLint or Prettier configured - follow existing code patterns
- No test framework - add Jest when implementing tests
- iOS 26+ supports Liquid Glass (expo-glass-effect), fallback to expo-blur
- Client connects to OpenCode server using @opencode-ai/sdk
