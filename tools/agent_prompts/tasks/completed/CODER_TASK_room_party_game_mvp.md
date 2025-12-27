# CODER TASK: Room - The Party Game (MVP)

**Created:** 2025-12-25
**Author:** Systems Architect
**Status:** PENDING

---

## CONTEXT

You are building "Room" - a cross-platform party game where players receive words and must identify the imposters among them. This is a social deduction game similar to "Spyfall."

**DO NOT DEVIATE FROM THIS BLUEPRINT. Execute precisely.**

---

## TECHNOLOGY STACK

| Layer | Technology | Version |
|-------|------------|---------|
| Framework | React Native | Latest |
| Dev Environment | Expo (Managed Workflow) | SDK 52 |
| Routing | Expo Router | v4 |
| State Management | Zustand | v5 |
| Backend / Realtime | Supabase | v2 |
| Haptics | expo-haptics | v14 |
| Animations | react-native-reanimated | v3 |
| Icons | @expo/vector-icons | v14 |

---

## IMPLEMENTATION BLUEPRINT

### PHASE 0: Project Initialization

**Step 0.1:** Create Expo project.

```bash
npx create-expo-app@latest room-party-game --template blank-typescript
cd room-party-game
```

**Step 0.2:** Install dependencies.

```bash
npx expo install expo-router expo-haptics expo-constants react-native-reanimated @expo/vector-icons
npm install @supabase/supabase-js zustand
```

**Step 0.3:** Configure Expo Router.

In `package.json`, set:
```json
{
  "main": "expo-router/entry"
}
```

In `app.json`, add:
```json
{
  "expo": {
    "scheme": "room-party-game",
    "plugins": ["expo-router"]
  }
}
```

**Step 0.4:** Create `.env` file at project root.

```
EXPO_PUBLIC_SUPABASE_URL=<YOUR_SUPABASE_URL>
EXPO_PUBLIC_SUPABASE_ANON_KEY=<YOUR_SUPABASE_ANON_KEY>
```

---

### PHASE 1: Data Models

**File:** `src/models/GameModels.ts` **(NEW)**

```typescript
// === ENUMS ===

export enum PlayerRole {
  GOOD = 'GOOD',
  IMPOSTER = 'IMPOSTER',
  BLANK = 'BLANK',
}

export enum GamePhase {
  LOBBY = 'LOBBY',
  REVEAL = 'REVEAL',
  DISCUSSION = 'DISCUSSION',
  VOTING = 'VOTING',
  TIE_BREAKER = 'TIE_BREAKER',
  RESULTS = 'RESULTS',
  GAME_END = 'GAME_END',
}

export enum WinningTeam {
  NONE = 'NONE',
  GOOD = 'GOOD',
  BAD = 'BAD',
}

// === INTERFACES ===

export interface Player {
  id: string;
  name: string;
  isHost: boolean;
  role: PlayerRole | null;
  word: string | null;
  isEliminated: boolean;
  votedFor: string | null;
}

export interface GameConfig {
  imposterCount: number;
  blankCount: number;
  category: string | null;
}

export interface WordPair {
  id: string;
  category: string;
  majorityWord: string;
  imposterWord: string;
}

export interface GameState {
  roomCode: string;
  hostId: string;
  players: Player[];
  config: GameConfig;
  phase: GamePhase;
  roundNumber: number;
  currentWord: WordPair | null;
  startingPlayerId: string | null;
  eliminatedThisRound: string | null;
  winningTeam: WinningTeam;
}

// === FACTORY ===

export const createDefaultGameState = (roomCode: string, hostId: string): GameState => ({
  roomCode,
  hostId,
  players: [],
  config: {
    imposterCount: 1,
    blankCount: 0,
    category: null,
  },
  phase: GamePhase.LOBBY,
  roundNumber: 1,
  currentWord: null,
  startingPlayerId: null,
  eliminatedThisRound: null,
  winningTeam: WinningTeam.NONE,
});

export const createPlayer = (id: string, name: string, isHost: boolean): Player => ({
  id,
  name,
  isHost,
  role: null,
  word: null,
  isEliminated: false,
  votedFor: null,
});
```

---

### PHASE 2: Supabase Setup

**Step 2.1:** Create Supabase project at [supabase.com](https://supabase.com).

**Step 2.2:** Run this SQL in the Supabase SQL Editor to create tables:

```sql
-- Word pairs table (static data)
CREATE TABLE word_pairs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  category TEXT NOT NULL,
  majority_word TEXT NOT NULL,
  imposter_word TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Rooms table (ephemeral game sessions)
CREATE TABLE rooms (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  room_code TEXT UNIQUE NOT NULL,
  host_id TEXT NOT NULL,
  game_state JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for room code lookups
CREATE INDEX idx_rooms_room_code ON rooms(room_code);

-- Enable Realtime on rooms table
ALTER PUBLICATION supabase_realtime ADD TABLE rooms;

-- Seed word pairs
INSERT INTO word_pairs (category, majority_word, imposter_word) VALUES
  ('Sports', 'Tennis', 'Badminton'),
  ('Sports', 'Basketball', 'Volleyball'),
  ('Sports', 'Soccer', 'Rugby'),
  ('Food', 'Pizza', 'Calzone'),
  ('Food', 'Sushi', 'Sashimi'),
  ('Food', 'Hamburger', 'Sandwich'),
  ('Animals', 'Dog', 'Wolf'),
  ('Animals', 'Cat', 'Lynx'),
  ('Animals', 'Horse', 'Donkey'),
  ('Movies', 'Star Wars', 'Star Trek'),
  ('Movies', 'Harry Potter', 'Lord of the Rings'),
  ('Movies', 'Marvel', 'DC'),
  ('Places', 'Beach', 'Lake'),
  ('Places', 'Mountain', 'Hill'),
  ('Places', 'City', 'Town'),
  ('Music', 'Rock', 'Metal'),
  ('Music', 'Hip Hop', 'R&B'),
  ('Music', 'Classical', 'Jazz');
```

**Step 2.3:** Set up RLS policies (enable read for word_pairs, read/write for rooms):

```sql
-- Enable RLS
ALTER TABLE word_pairs ENABLE ROW LEVEL SECURITY;
ALTER TABLE rooms ENABLE ROW LEVEL SECURITY;

-- Word pairs: anyone can read
CREATE POLICY "Anyone can read word_pairs" ON word_pairs
  FOR SELECT USING (true);

-- Rooms: anyone can read
CREATE POLICY "Anyone can read rooms" ON rooms
  FOR SELECT USING (true);

-- Rooms: anyone can insert
CREATE POLICY "Anyone can create rooms" ON rooms
  FOR INSERT WITH CHECK (true);

-- Rooms: anyone can update
CREATE POLICY "Anyone can update rooms" ON rooms
  FOR UPDATE USING (true);

-- Rooms: anyone can delete
CREATE POLICY "Anyone can delete rooms" ON rooms
  FOR DELETE USING (true);
```

---

### PHASE 3: Supabase Client

**File:** `src/lib/supabase.ts` **(NEW)**

```typescript
import { createClient } from '@supabase/supabase-js';
import Constants from 'expo-constants';

const supabaseUrl = Constants.expoConfig?.extra?.supabaseUrl || process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = Constants.expoConfig?.extra?.supabaseAnonKey || process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);
```

---

### PHASE 4: Utility Functions

**File:** `src/lib/roomCode.ts` **(NEW)**

```typescript
const CHARACTERS = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'; // Excluded I, O, 0, 1 for clarity

export const generateRoomCode = (): string => {
  let code = '';
  for (let i = 0; i < 4; i++) {
    code += CHARACTERS.charAt(Math.floor(Math.random() * CHARACTERS.length));
  }
  return code;
};
```

**File:** `src/lib/uuid.ts` **(NEW)**

```typescript
export const generateUUID = (): string => {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, (c) => {
    const r = (Math.random() * 16) | 0;
    const v = c === 'x' ? r : (r & 0x3) | 0x8;
    return v.toString(16);
  });
};
```

---

### PHASE 5: Game Logic

**File:** `src/logic/RoleDistributor.ts` **(NEW)**

```typescript
import { Player, PlayerRole, GameConfig, WordPair } from '../models/GameModels';

const shuffleArray = <T>(array: T[]): T[] => {
  const shuffled = [...array];
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }
  return shuffled;
};

export const distributeRoles = (
  players: Player[],
  config: GameConfig,
  wordPair: WordPair
): Player[] => {
  const { imposterCount, blankCount } = config;
  const totalSpecial = imposterCount + blankCount;

  // Validation: Must have at least 1 Good player
  if (players.length <= totalSpecial) {
    throw new Error(
      `Invalid configuration: ${players.length} players cannot support ${imposterCount} imposters and ${blankCount} blanks. Need at least ${totalSpecial + 1} players.`
    );
  }

  const shuffled = shuffleArray(players);

  return shuffled.map((player, index) => {
    if (index < imposterCount) {
      return { ...player, role: PlayerRole.IMPOSTER, word: wordPair.imposterWord };
    } else if (index < imposterCount + blankCount) {
      return { ...player, role: PlayerRole.BLANK, word: null };
    } else {
      return { ...player, role: PlayerRole.GOOD, word: wordPair.majorityWord };
    }
  });
};
```

**File:** `src/logic/GameLogic.ts` **(NEW)**

```typescript
import { Player, PlayerRole, WinningTeam } from '../models/GameModels';

export const selectStartingPlayer = (players: Player[]): string | null => {
  const eligible = players.filter(
    (p) => !p.isEliminated && p.role !== PlayerRole.BLANK
  );

  if (eligible.length === 0) return null;

  const randomIndex = Math.floor(Math.random() * eligible.length);
  return eligible[randomIndex].id;
};

export interface VoteResult {
  eliminatedId: string | null;
  isTie: boolean;
}

export const resolveVotes = (players: Player[]): VoteResult => {
  const activePlayers = players.filter((p) => !p.isEliminated);
  const voteCount: Record<string, number> = {};

  // Count votes
  for (const player of activePlayers) {
    if (player.votedFor) {
      voteCount[player.votedFor] = (voteCount[player.votedFor] || 0) + 1;
    }
  }

  // Find max votes
  const counts = Object.entries(voteCount);
  if (counts.length === 0) {
    return { eliminatedId: null, isTie: true };
  }

  const maxVotes = Math.max(...counts.map(([, v]) => v));
  const topVoted = counts.filter(([, v]) => v === maxVotes);

  if (topVoted.length > 1) {
    return { eliminatedId: null, isTie: true };
  }

  return { eliminatedId: topVoted[0][0], isTie: false };
};

export const checkWinCondition = (players: Player[]): WinningTeam => {
  const active = players.filter((p) => !p.isEliminated);

  const imposters = active.filter((p) => p.role === PlayerRole.IMPOSTER).length;
  const blanks = active.filter((p) => p.role === PlayerRole.BLANK).length;
  const goods = active.filter((p) => p.role === PlayerRole.GOOD).length;

  // GOOD WINS: All imposters and blanks eliminated
  if (imposters === 0 && blanks === 0) {
    return WinningTeam.GOOD;
  }

  // BAD WINS: Imposters + Blanks >= Good players
  if (imposters + blanks >= goods) {
    return WinningTeam.BAD;
  }

  return WinningTeam.NONE;
};
```

---

### PHASE 6: Zustand Store

**File:** `src/hooks/useGameStore.ts` **(NEW)**

```typescript
import { create } from 'zustand';
import { GameState, Player, GamePhase, WinningTeam, createDefaultGameState } from '../models/GameModels';

interface GameStore {
  // State
  gameState: GameState | null;
  localPlayerId: string | null;
  
  // Setters
  setGameState: (state: GameState) => void;
  setLocalPlayerId: (id: string) => void;
  
  // Helpers
  getLocalPlayer: () => Player | null;
  isHost: () => boolean;
  reset: () => void;
}

export const useGameStore = create<GameStore>((set, get) => ({
  gameState: null,
  localPlayerId: null,

  setGameState: (state) => set({ gameState: state }),
  setLocalPlayerId: (id) => set({ localPlayerId: id }),

  getLocalPlayer: () => {
    const { gameState, localPlayerId } = get();
    if (!gameState || !localPlayerId) return null;
    return gameState.players.find((p) => p.id === localPlayerId) || null;
  },

  isHost: () => {
    const { gameState, localPlayerId } = get();
    return gameState?.hostId === localPlayerId;
  },

  reset: () => set({ gameState: null, localPlayerId: null }),
}));
```

---

### PHASE 7: Supabase Hooks

**File:** `src/hooks/useSupabaseRoom.ts` **(NEW)**

```typescript
import { useEffect, useCallback } from 'react';
import { supabase } from '../lib/supabase';
import { useGameStore } from './useGameStore';
import { GameState, WordPair } from '../models/GameModels';

export const useSupabaseRoom = (roomCode: string | null) => {
  const { setGameState, gameState } = useGameStore();

  // Subscribe to room changes
  useEffect(() => {
    if (!roomCode) return;

    const channel = supabase
      .channel(`room:${roomCode}`)
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'rooms',
          filter: `room_code=eq.${roomCode}`,
        },
        (payload) => {
          if (payload.new && 'game_state' in payload.new) {
            setGameState(payload.new.game_state as GameState);
          }
        }
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, [roomCode, setGameState]);

  // Fetch initial room state
  const fetchRoom = useCallback(async () => {
    if (!roomCode) return null;

    const { data, error } = await supabase
      .from('rooms')
      .select('*')
      .eq('room_code', roomCode)
      .single();

    if (error || !data) return null;
    
    setGameState(data.game_state as GameState);
    return data;
  }, [roomCode, setGameState]);

  // Update game state (HOST ONLY)
  const updateGameState = useCallback(
    async (newState: GameState) => {
      if (!roomCode) return;

      await supabase
        .from('rooms')
        .update({ game_state: newState })
        .eq('room_code', roomCode);
    },
    [roomCode]
  );

  // Fetch random word pair
  const fetchRandomWordPair = useCallback(async (category?: string): Promise<WordPair | null> => {
    let query = supabase.from('word_pairs').select('*');
    
    if (category) {
      query = query.eq('category', category);
    }

    const { data, error } = await query;

    if (error || !data || data.length === 0) return null;

    const randomIndex = Math.floor(Math.random() * data.length);
    const row = data[randomIndex];
    
    return {
      id: row.id,
      category: row.category,
      majorityWord: row.majority_word,
      imposterWord: row.imposter_word,
    };
  }, []);

  return {
    fetchRoom,
    updateGameState,
    fetchRandomWordPair,
  };
};
```

---

### PHASE 8: Screen Components

**File:** `app/_layout.tsx` **(NEW)**

```typescript
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack
      screenOptions={{
        headerStyle: { backgroundColor: '#1a1a2e' },
        headerTintColor: '#eee',
        headerTitleStyle: { fontWeight: 'bold' },
        contentStyle: { backgroundColor: '#16213e' },
      }}
    >
      <Stack.Screen name="index" options={{ title: 'Room' }} />
      <Stack.Screen name="lobby/[roomCode]" options={{ title: 'Lobby' }} />
      <Stack.Screen name="game/[roomCode]" options={{ title: 'Game', headerShown: false }} />
    </Stack>
  );
}
```

**File:** `app/index.tsx` **(NEW)**

```typescript
import { useState } from 'react';
import { View, Text, TextInput, TouchableOpacity, StyleSheet, Alert } from 'react-native';
import { router } from 'expo-router';
import { supabase } from '../src/lib/supabase';
import { generateRoomCode } from '../src/lib/roomCode';
import { generateUUID } from '../src/lib/uuid';
import { createDefaultGameState, createPlayer } from '../src/models/GameModels';
import { useGameStore } from '../src/hooks/useGameStore';

export default function HomeScreen() {
  const [playerName, setPlayerName] = useState('');
  const [joinCode, setJoinCode] = useState('');
  const { setLocalPlayerId, setGameState } = useGameStore();

  const handleCreateRoom = async () => {
    if (!playerName.trim()) {
      Alert.alert('Error', 'Please enter your name');
      return;
    }

    const playerId = generateUUID();
    const roomCode = generateRoomCode();
    const gameState = createDefaultGameState(roomCode, playerId);
    const player = createPlayer(playerId, playerName.trim(), true);
    gameState.players = [player];

    const { error } = await supabase.from('rooms').insert({
      room_code: roomCode,
      host_id: playerId,
      game_state: gameState,
    });

    if (error) {
      Alert.alert('Error', 'Failed to create room');
      return;
    }

    setLocalPlayerId(playerId);
    setGameState(gameState);
    router.push(`/lobby/${roomCode}`);
  };

  const handleJoinRoom = async () => {
    if (!playerName.trim()) {
      Alert.alert('Error', 'Please enter your name');
      return;
    }
    if (!joinCode.trim() || joinCode.length !== 4) {
      Alert.alert('Error', 'Please enter a valid 4-character room code');
      return;
    }

    const code = joinCode.toUpperCase();
    
    // Fetch room
    const { data, error } = await supabase
      .from('rooms')
      .select('*')
      .eq('room_code', code)
      .single();

    if (error || !data) {
      Alert.alert('Error', 'Room not found');
      return;
    }

    const gameState = data.game_state as any;
    const playerId = generateUUID();
    const player = createPlayer(playerId, playerName.trim(), false);
    
    gameState.players.push(player);

    // Update room with new player
    await supabase
      .from('rooms')
      .update({ game_state: gameState })
      .eq('room_code', code);

    setLocalPlayerId(playerId);
    setGameState(gameState);
    router.push(`/lobby/${code}`);
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>🎉 Room</Text>
      <Text style={styles.subtitle}>The Party Game</Text>

      <TextInput
        style={styles.input}
        placeholder="Your Name"
        placeholderTextColor="#888"
        value={playerName}
        onChangeText={setPlayerName}
        maxLength={20}
      />

      <TouchableOpacity style={styles.primaryButton} onPress={handleCreateRoom}>
        <Text style={styles.buttonText}>Create Room</Text>
      </TouchableOpacity>

      <View style={styles.divider}>
        <View style={styles.dividerLine} />
        <Text style={styles.dividerText}>OR</Text>
        <View style={styles.dividerLine} />
      </View>

      <TextInput
        style={styles.input}
        placeholder="Room Code"
        placeholderTextColor="#888"
        value={joinCode}
        onChangeText={setJoinCode}
        maxLength={4}
        autoCapitalize="characters"
      />

      <TouchableOpacity style={styles.secondaryButton} onPress={handleJoinRoom}>
        <Text style={styles.buttonText}>Join Room</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 24,
    backgroundColor: '#16213e',
  },
  title: {
    fontSize: 48,
    fontWeight: 'bold',
    color: '#e94560',
    marginBottom: 8,
  },
  subtitle: {
    fontSize: 18,
    color: '#aaa',
    marginBottom: 48,
  },
  input: {
    width: '100%',
    backgroundColor: '#1a1a2e',
    borderRadius: 12,
    padding: 16,
    fontSize: 18,
    color: '#fff',
    marginBottom: 16,
    textAlign: 'center',
  },
  primaryButton: {
    width: '100%',
    backgroundColor: '#e94560',
    borderRadius: 12,
    padding: 16,
    alignItems: 'center',
  },
  secondaryButton: {
    width: '100%',
    backgroundColor: '#0f3460',
    borderRadius: 12,
    padding: 16,
    alignItems: 'center',
  },
  buttonText: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#fff',
  },
  divider: {
    flexDirection: 'row',
    alignItems: 'center',
    marginVertical: 24,
    width: '100%',
  },
  dividerLine: {
    flex: 1,
    height: 1,
    backgroundColor: '#333',
  },
  dividerText: {
    color: '#666',
    paddingHorizontal: 16,
  },
});
```

**File:** `app/lobby/[roomCode].tsx` **(NEW)**

```typescript
import { useEffect } from 'react';
import { View, Text, FlatList, TouchableOpacity, StyleSheet, Alert } from 'react-native';
import { useLocalSearchParams, router } from 'expo-router';
import * as Haptics from 'expo-haptics';
import { useGameStore } from '../../src/hooks/useGameStore';
import { useSupabaseRoom } from '../../src/hooks/useSupabaseRoom';
import { GamePhase } from '../../src/models/GameModels';
import { distributeRoles } from '../../src/logic/RoleDistributor';
import { selectStartingPlayer } from '../../src/logic/GameLogic';

const MIN_PLAYERS = 4;

export default function LobbyScreen() {
  const { roomCode } = useLocalSearchParams<{ roomCode: string }>();
  const { gameState, isHost } = useGameStore();
  const { fetchRoom, updateGameState, fetchRandomWordPair } = useSupabaseRoom(roomCode);

  useEffect(() => {
    fetchRoom();
  }, [fetchRoom]);

  const handleStartGame = async () => {
    if (!gameState) return;

    if (gameState.players.length < MIN_PLAYERS) {
      Alert.alert('Not Enough Players', `Need at least ${MIN_PLAYERS} players to start.`);
      return;
    }

    // Fetch random word
    const wordPair = await fetchRandomWordPair();
    if (!wordPair) {
      Alert.alert('Error', 'Failed to load word. Try again.');
      return;
    }

    try {
      // Distribute roles
      const playersWithRoles = distributeRoles(
        gameState.players,
        gameState.config,
        wordPair
      );

      // Select starting player
      const startingPlayerId = selectStartingPlayer(playersWithRoles);

      // Update state
      const newState = {
        ...gameState,
        players: playersWithRoles,
        currentWord: wordPair,
        startingPlayerId,
        phase: GamePhase.REVEAL,
      };

      await updateGameState(newState);
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
      router.replace(`/game/${roomCode}`);
    } catch (err: any) {
      Alert.alert('Error', err.message);
    }
  };

  if (!gameState) {
    return (
      <View style={styles.container}>
        <Text style={styles.loadingText}>Loading...</Text>
      </View>
    );
  }

  return (
    <View style={styles.container}>
      <View style={styles.codeContainer}>
        <Text style={styles.codeLabel}>Room Code</Text>
        <Text style={styles.codeValue}>{roomCode}</Text>
      </View>

      <Text style={styles.playersTitle}>
        Players ({gameState.players.length})
      </Text>

      <FlatList
        data={gameState.players}
        keyExtractor={(item) => item.id}
        style={styles.playerList}
        renderItem={({ item }) => (
          <View style={styles.playerRow}>
            <Text style={styles.playerName}>
              {item.name} {item.isHost ? '👑' : ''}
            </Text>
          </View>
        )}
      />

      {isHost() && (
        <TouchableOpacity
          style={[
            styles.startButton,
            gameState.players.length < MIN_PLAYERS && styles.startButtonDisabled,
          ]}
          onPress={handleStartGame}
          disabled={gameState.players.length < MIN_PLAYERS}
        >
          <Text style={styles.startButtonText}>
            {gameState.players.length < MIN_PLAYERS
              ? `Need ${MIN_PLAYERS - gameState.players.length} more players`
              : 'Start Game'}
          </Text>
        </TouchableOpacity>
      )}

      {!isHost() && (
        <Text style={styles.waitingText}>Waiting for host to start...</Text>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 24,
    backgroundColor: '#16213e',
  },
  loadingText: {
    color: '#fff',
    fontSize: 18,
    textAlign: 'center',
    marginTop: 48,
  },
  codeContainer: {
    alignItems: 'center',
    marginBottom: 32,
    padding: 24,
    backgroundColor: '#1a1a2e',
    borderRadius: 16,
  },
  codeLabel: {
    fontSize: 14,
    color: '#888',
    marginBottom: 8,
  },
  codeValue: {
    fontSize: 48,
    fontWeight: 'bold',
    color: '#e94560',
    letterSpacing: 8,
  },
  playersTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#fff',
    marginBottom: 16,
  },
  playerList: {
    flex: 1,
  },
  playerRow: {
    backgroundColor: '#1a1a2e',
    padding: 16,
    borderRadius: 8,
    marginBottom: 8,
  },
  playerName: {
    fontSize: 18,
    color: '#fff',
  },
  startButton: {
    backgroundColor: '#e94560',
    padding: 16,
    borderRadius: 12,
    alignItems: 'center',
  },
  startButtonDisabled: {
    backgroundColor: '#444',
  },
  startButtonText: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#fff',
  },
  waitingText: {
    fontSize: 16,
    color: '#888',
    textAlign: 'center',
  },
});
```

**File:** `app/game/[roomCode].tsx` **(NEW)**

```typescript
import { useEffect } from 'react';
import { View, Text, StyleSheet, TouchableOpacity, FlatList, Alert } from 'react-native';
import { useLocalSearchParams, router } from 'expo-router';
import * as Haptics from 'expo-haptics';
import { useGameStore } from '../../src/hooks/useGameStore';
import { useSupabaseRoom } from '../../src/hooks/useSupabaseRoom';
import { GamePhase, PlayerRole, WinningTeam } from '../../src/models/GameModels';
import { resolveVotes, checkWinCondition, selectStartingPlayer } from '../../src/logic/GameLogic';

export default function GameScreen() {
  const { roomCode } = useLocalSearchParams<{ roomCode: string }>();
  const { gameState, getLocalPlayer, isHost, localPlayerId } = useGameStore();
  const { fetchRoom, updateGameState } = useSupabaseRoom(roomCode);

  useEffect(() => {
    fetchRoom();
  }, [fetchRoom]);

  useEffect(() => {
    if (gameState?.phase === GamePhase.REVEAL) {
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
    }
  }, [gameState?.phase]);

  const localPlayer = getLocalPlayer();

  const handleProceedToDiscussion = async () => {
    if (!gameState || !isHost()) return;
    await updateGameState({ ...gameState, phase: GamePhase.DISCUSSION });
  };

  const handleProceedToVoting = async () => {
    if (!gameState || !isHost()) return;
    // Reset votes
    const resetPlayers = gameState.players.map((p) => ({ ...p, votedFor: null }));
    await updateGameState({ ...gameState, players: resetPlayers, phase: GamePhase.VOTING });
  };

  const handleVote = async (targetId: string) => {
    if (!gameState || !localPlayerId) return;

    const updatedPlayers = gameState.players.map((p) =>
      p.id === localPlayerId ? { ...p, votedFor: targetId } : p
    );

    await updateGameState({ ...gameState, players: updatedPlayers });
  };

  const handleResolveVotes = async () => {
    if (!gameState || !isHost()) return;

    const result = resolveVotes(gameState.players);

    if (result.isTie) {
      // Check if already in tie breaker
      if (gameState.phase === GamePhase.TIE_BREAKER) {
        // Second tie: No death
        Alert.alert('Double Tie!', 'The village could not decide. No one is eliminated.');
        const resetPlayers = gameState.players.map((p) => ({ ...p, votedFor: null }));
        await updateGameState({
          ...gameState,
          players: resetPlayers,
          phase: GamePhase.DISCUSSION,
          roundNumber: gameState.roundNumber + 1,
          startingPlayerId: selectStartingPlayer(gameState.players),
        });
      } else {
        // First tie: Go to tie breaker
        const resetPlayers = gameState.players.map((p) => ({ ...p, votedFor: null }));
        await updateGameState({ ...gameState, players: resetPlayers, phase: GamePhase.TIE_BREAKER });
      }
      return;
    }

    // Eliminate player
    const eliminatedPlayers = gameState.players.map((p) =>
      p.id === result.eliminatedId ? { ...p, isEliminated: true } : p
    );

    // Check win condition
    const winner = checkWinCondition(eliminatedPlayers);

    if (winner !== WinningTeam.NONE) {
      await updateGameState({
        ...gameState,
        players: eliminatedPlayers,
        eliminatedThisRound: result.eliminatedId,
        winningTeam: winner,
        phase: GamePhase.GAME_END,
      });
    } else {
      // Continue to results, then next round
      await updateGameState({
        ...gameState,
        players: eliminatedPlayers,
        eliminatedThisRound: result.eliminatedId,
        phase: GamePhase.RESULTS,
      });
    }
  };

  const handleNextRound = async () => {
    if (!gameState || !isHost()) return;

    const resetPlayers = gameState.players.map((p) => ({ ...p, votedFor: null }));
    const startingPlayerId = selectStartingPlayer(resetPlayers);

    await updateGameState({
      ...gameState,
      players: resetPlayers,
      phase: GamePhase.DISCUSSION,
      roundNumber: gameState.roundNumber + 1,
      startingPlayerId,
      eliminatedThisRound: null,
    });
  };

  const handlePlayAgain = () => {
    router.replace('/');
  };

  if (!gameState || !localPlayer) {
    return (
      <View style={styles.container}>
        <Text style={styles.text}>Loading...</Text>
      </View>
    );
  }

  // REVEAL PHASE
  if (gameState.phase === GamePhase.REVEAL) {
    return (
      <View style={styles.container}>
        <View style={styles.card}>
          {localPlayer.role === PlayerRole.BLANK ? (
            <>
              <Text style={styles.roleText}>You are</Text>
              <Text style={styles.roleBlank}>BLANK</Text>
              <Text style={styles.wordHint}>You have no word. Blend in!</Text>
            </>
          ) : (
            <>
              <Text style={styles.roleText}>You are</Text>
              <Text
                style={[
                  styles.roleType,
                  localPlayer.role === PlayerRole.IMPOSTER && styles.roleImposter,
                ]}
              >
                {localPlayer.role === PlayerRole.GOOD ? '✓ GOOD' : '✗ IMPOSTER'}
              </Text>
              <Text style={styles.wordLabel}>Your Word</Text>
              <Text style={styles.wordValue}>{localPlayer.word}</Text>
            </>
          )}
        </View>

        {isHost() && (
          <TouchableOpacity style={styles.button} onPress={handleProceedToDiscussion}>
            <Text style={styles.buttonText}>Start Discussion</Text>
          </TouchableOpacity>
        )}
      </View>
    );
  }

  // DISCUSSION / TIE_BREAKER PHASE
  if (gameState.phase === GamePhase.DISCUSSION || gameState.phase === GamePhase.TIE_BREAKER) {
    const startingPlayer = gameState.players.find((p) => p.id === gameState.startingPlayerId);
    return (
      <View style={styles.container}>
        <Text style={styles.phaseTitle}>
          {gameState.phase === GamePhase.TIE_BREAKER ? '⚖️ Tie Breaker!' : '💬 Discussion'}
        </Text>
        <Text style={styles.roundText}>Round {gameState.roundNumber}</Text>
        <Text style={styles.startingText}>
          {startingPlayer?.name} starts the discussion
        </Text>

        {isHost() && (
          <TouchableOpacity style={styles.button} onPress={handleProceedToVoting}>
            <Text style={styles.buttonText}>Proceed to Voting</Text>
          </TouchableOpacity>
        )}
      </View>
    );
  }

  // VOTING PHASE
  if (gameState.phase === GamePhase.VOTING) {
    const activePlayers = gameState.players.filter((p) => !p.isEliminated && p.id !== localPlayerId);
    const allVoted = gameState.players
      .filter((p) => !p.isEliminated)
      .every((p) => p.votedFor !== null);

    return (
      <View style={styles.container}>
        <Text style={styles.phaseTitle}>🗳️ Vote</Text>
        <Text style={styles.voteInstruction}>Select who to eliminate</Text>

        <FlatList
          data={activePlayers}
          keyExtractor={(item) => item.id}
          numColumns={2}
          style={styles.voteGrid}
          renderItem={({ item }) => (
            <TouchableOpacity
              style={[
                styles.voteCard,
                localPlayer.votedFor === item.id && styles.voteCardSelected,
              ]}
              onPress={() => handleVote(item.id)}
            >
              <Text style={styles.voteName}>{item.name}</Text>
            </TouchableOpacity>
          )}
        />

        {localPlayer.votedFor && (
          <Text style={styles.votedText}>
            You voted for:{' '}
            {gameState.players.find((p) => p.id === localPlayer.votedFor)?.name}
          </Text>
        )}

        {isHost() && allVoted && (
          <TouchableOpacity style={styles.button} onPress={handleResolveVotes}>
            <Text style={styles.buttonText}>Reveal Votes</Text>
          </TouchableOpacity>
        )}
      </View>
    );
  }

  // RESULTS PHASE
  if (gameState.phase === GamePhase.RESULTS) {
    const eliminated = gameState.players.find((p) => p.id === gameState.eliminatedThisRound);
    return (
      <View style={styles.container}>
        <Text style={styles.phaseTitle}>🔍 Eliminated</Text>
        <View style={styles.resultCard}>
          <Text style={styles.eliminatedName}>{eliminated?.name}</Text>
          <Text
            style={[
              styles.eliminatedRole,
              eliminated?.role === PlayerRole.IMPOSTER && styles.roleImposter,
            ]}
          >
            was {eliminated?.role}
          </Text>
        </View>

        {isHost() && (
          <TouchableOpacity style={styles.button} onPress={handleNextRound}>
            <Text style={styles.buttonText}>Next Round</Text>
          </TouchableOpacity>
        )}
      </View>
    );
  }

  // GAME_END PHASE
  if (gameState.phase === GamePhase.GAME_END) {
    return (
      <View style={styles.container}>
        <Text style={styles.phaseTitle}>
          {gameState.winningTeam === WinningTeam.GOOD ? '🎉 Good Wins!' : '😈 Imposters Win!'}
        </Text>

        <Text style={styles.revealTitle}>All Roles Revealed</Text>
        <FlatList
          data={gameState.players}
          keyExtractor={(item) => item.id}
          style={styles.revealList}
          renderItem={({ item }) => (
            <View style={styles.revealRow}>
              <Text style={styles.revealName}>{item.name}</Text>
              <Text
                style={[
                  styles.revealRole,
                  item.role === PlayerRole.IMPOSTER && styles.roleImposter,
                  item.role === PlayerRole.BLANK && styles.roleBlank,
                ]}
              >
                {item.role} {item.word ? `(${item.word})` : ''}
              </Text>
            </View>
          )}
        />

        <TouchableOpacity style={styles.button} onPress={handlePlayAgain}>
          <Text style={styles.buttonText}>Play Again</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return null;
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 24,
    backgroundColor: '#16213e',
    justifyContent: 'center',
  },
  text: {
    color: '#fff',
    fontSize: 18,
    textAlign: 'center',
  },
  card: {
    backgroundColor: '#1a1a2e',
    borderRadius: 24,
    padding: 48,
    alignItems: 'center',
    marginBottom: 32,
  },
  roleText: {
    fontSize: 18,
    color: '#888',
    marginBottom: 8,
  },
  roleType: {
    fontSize: 36,
    fontWeight: 'bold',
    color: '#4ade80',
    marginBottom: 24,
  },
  roleImposter: {
    color: '#e94560',
  },
  roleBlank: {
    fontSize: 36,
    fontWeight: 'bold',
    color: '#888',
  },
  wordLabel: {
    fontSize: 14,
    color: '#888',
    marginBottom: 8,
  },
  wordValue: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#fff',
  },
  wordHint: {
    fontSize: 16,
    color: '#666',
    marginTop: 16,
  },
  button: {
    backgroundColor: '#e94560',
    padding: 16,
    borderRadius: 12,
    alignItems: 'center',
    marginTop: 16,
  },
  buttonText: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#fff',
  },
  phaseTitle: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#fff',
    textAlign: 'center',
    marginBottom: 16,
  },
  roundText: {
    fontSize: 18,
    color: '#888',
    textAlign: 'center',
    marginBottom: 8,
  },
  startingText: {
    fontSize: 18,
    color: '#e94560',
    textAlign: 'center',
    marginBottom: 32,
  },
  voteInstruction: {
    fontSize: 16,
    color: '#888',
    textAlign: 'center',
    marginBottom: 24,
  },
  voteGrid: {
    flexGrow: 0,
    marginBottom: 24,
  },
  voteCard: {
    flex: 1,
    backgroundColor: '#1a1a2e',
    padding: 24,
    margin: 8,
    borderRadius: 12,
    alignItems: 'center',
  },
  voteCardSelected: {
    backgroundColor: '#e94560',
  },
  voteName: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#fff',
  },
  votedText: {
    fontSize: 16,
    color: '#4ade80',
    textAlign: 'center',
    marginBottom: 16,
  },
  resultCard: {
    backgroundColor: '#1a1a2e',
    borderRadius: 16,
    padding: 32,
    alignItems: 'center',
    marginBottom: 32,
  },
  eliminatedName: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#fff',
    marginBottom: 8,
  },
  eliminatedRole: {
    fontSize: 20,
    color: '#4ade80',
  },
  revealTitle: {
    fontSize: 18,
    color: '#888',
    textAlign: 'center',
    marginBottom: 16,
  },
  revealList: {
    marginBottom: 24,
  },
  revealRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    backgroundColor: '#1a1a2e',
    padding: 16,
    borderRadius: 8,
    marginBottom: 8,
  },
  revealName: {
    fontSize: 16,
    color: '#fff',
  },
  revealRole: {
    fontSize: 16,
    color: '#4ade80',
  },
});
```

---

### PHASE 9: Verification Checklist

The Coder MUST verify each item:

- [ ] `npm run start` launches Expo without errors.
- [ ] Creating a room generates a 4-character code.
- [ ] Joining a room with correct code shows updated player list.
- [ ] Joining non-existent room shows error alert.
- [ ] Starting game with < 4 players is prevented.
- [ ] Starting game distributes roles correctly (1 imposter, rest good).
- [ ] REVEAL phase shows correct word per role.
- [ ] Discussion phase shows correct starting player.
- [ ] Voting selects a player; vote is persisted.
- [ ] Resolving votes eliminates correct player.
- [ ] Win condition triggers GAME_END when met.
- [ ] GAME_END reveals all roles.
- [ ] Haptic feedback fires on game start.

---

### COMPLETION PROTOCOL

Upon successful verification:

1.  Append entry to `tools/agent_prompts/tasks/COMPLETED_LOG.md`:
    ```
    [2025-12-25] CODER_TASK_room_party_game_mvp.md - COMPLETE
    ```
2.  Move this file to `tools/agent_prompts/tasks/completed/`.

---

**END OF BLUEPRINT. EXECUTE.**
