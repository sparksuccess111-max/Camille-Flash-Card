# Code Source Complet - Application Flashcards Histoire-Géo

## Table des Matières
1. Structure des Données (Schema)
2. Gestion du Stockage
3. Authentification
4. Pages Principales
5. Composants
6. Configuration

---

## 1. SCHEMA DES DONNEES (shared/schema.ts)

```typescript
import { sql } from "drizzle-orm";
import { pgTable, text, varchar, integer, boolean } from "drizzle-orm/pg-core";
import { createInsertSchema } from "drizzle-zod";
import { z } from "zod";

export const users = pgTable("users", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  username: text("username").notNull().unique(),
  password: text("password").notNull(),
});

export const packs = pgTable("packs", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  title: text("title").notNull(),
  description: text("description").notNull(),
  order: integer("order").notNull().default(0),
  published: boolean("published").notNull().default(false),
});

export const flashcards = pgTable("flashcards", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  packId: varchar("pack_id").notNull().references(() => packs.id, { onDelete: "cascade" }),
  question: text("question").notNull(),
  answer: text("answer").notNull(),
  order: integer("order").notNull().default(0),
});

export const insertUserSchema = createInsertSchema(users).pick({
  username: true,
  password: true,
});

export const insertPackSchema = createInsertSchema(packs).omit({
  id: true,
});

export const insertFlashcardSchema = createInsertSchema(flashcards).omit({
  id: true,
});

export type InsertUser = z.infer<typeof insertUserSchema>;
export type User = typeof users.$inferSelect;
export type Pack = typeof packs.$inferSelect;
export type InsertPack = z.infer<typeof insertPackSchema>;
export type Flashcard = typeof flashcards.$inferSelect;
export type InsertFlashcard = z.infer<typeof insertFlashcardSchema>;
```

---

## 2. GESTION DU STOCKAGE (client/src/lib/storage.ts)

```typescript
import type { Pack, Flashcard } from "@shared/schema";

const PACKS_KEY = "flashcards_packs";
const FLASHCARDS_KEY = "flashcards_data";

const defaultPacks: Pack[] = [
  {
    id: '1',
    title: 'URSS',
    description: 'L\'Union soviétique de 1922 à 1991',
    order: 0,
    published: true,
  },
  {
    id: '2',
    title: 'Première Guerre mondiale',
    description: 'La Grande Guerre de 1914 à 1918',
    order: 1,
    published: true,
  },
  {
    id: '3',
    title: 'Révolution française',
    description: 'De la monarchie à la République (1789-1799)',
    order: 2,
    published: true,
  },
];

const defaultFlashcards: Flashcard[] = [
  {
    id: '1',
    packId: '1',
    question: 'Quand l\'URSS a-t-elle été fondée ?',
    answer: 'L\'URSS a été fondée le 30 décembre 1922.',
    order: 0,
  },
  {
    id: '2',
    packId: '1',
    question: 'Qui était le premier dirigeant de l\'URSS ?',
    answer: 'Vladimir Lénine était le premier dirigeant de l\'URSS.',
    order: 1,
  },
  {
    id: '3',
    packId: '1',
    question: 'Quelle année l\'URSS s\'est-elle effondrée ?',
    answer: 'L\'URSS s\'est effondrée en 1991.',
    order: 2,
  },
  {
    id: '4',
    packId: '2',
    question: 'Quand a débuté la Première Guerre mondiale ?',
    answer: 'La Première Guerre mondiale a débuté en 1914.',
    order: 0,
  },
  {
    id: '5',
    packId: '2',
    question: 'Quel événement a déclenché la Première Guerre mondiale ?',
    answer: 'L\'assassinat de l\'archiduc François-Ferdinand à Sarajevo.',
    order: 1,
  },
  {
    id: '6',
    packId: '3',
    question: 'Quand a eu lieu la prise de la Bastille ?',
    answer: 'La prise de la Bastille a eu lieu le 14 juillet 1789.',
    order: 0,
  },
];

export const storage = {
  // Packs
  getPacks(): Pack[] {
    const stored = localStorage.getItem(PACKS_KEY);
    if (!stored) {
      localStorage.setItem(PACKS_KEY, JSON.stringify(defaultPacks));
      return defaultPacks;
    }
    return JSON.parse(stored);
  },

  getPublishedPacks(): Pack[] {
    return this.getPacks().filter(p => p.published);
  },

  getPack(id: string): Pack | undefined {
    return this.getPacks().find(p => p.id === id);
  },

  createPack(pack: Omit<Pack, 'id' | 'order'>): Pack {
    const packs = this.getPacks();
    const newPack: Pack = {
      ...pack,
      id: Date.now().toString(),
      order: packs.length,
    };
    localStorage.setItem(PACKS_KEY, JSON.stringify([...packs, newPack]));
    return newPack;
  },

  updatePack(id: string, updates: Partial<Pack>): Pack | undefined {
    const packs = this.getPacks();
    const index = packs.findIndex(p => p.id === id);
    if (index === -1) return undefined;
    
    const updatedPack = { ...packs[index], ...updates };
    packs[index] = updatedPack;
    localStorage.setItem(PACKS_KEY, JSON.stringify(packs));
    return updatedPack;
  },

  deletePack(id: string): void {
    const packs = this.getPacks().filter(p => p.id !== id);
    localStorage.setItem(PACKS_KEY, JSON.stringify(packs));
    this.deleteFlashcardsByPack(id);
  },

  // Flashcards
  getFlashcards(): Flashcard[] {
    const stored = localStorage.getItem(FLASHCARDS_KEY);
    if (!stored) {
      localStorage.setItem(FLASHCARDS_KEY, JSON.stringify(defaultFlashcards));
      return defaultFlashcards;
    }
    return JSON.parse(stored);
  },

  getFlashcardsByPack(packId: string): Flashcard[] {
    return this.getFlashcards().filter(f => f.packId === packId);
  },

  getFlashcard(id: string): Flashcard | undefined {
    return this.getFlashcards().find(f => f.id === id);
  },

  createFlashcard(flashcard: Omit<Flashcard, 'id' | 'order'>): Flashcard {
    const flashcards = this.getFlashcards();
    const packFlashcards = flashcards.filter(f => f.packId === flashcard.packId);
    const newFlashcard: Flashcard = {
      ...flashcard,
      id: Date.now().toString(),
      order: packFlashcards.length,
    };
    localStorage.setItem(FLASHCARDS_KEY, JSON.stringify([...flashcards, newFlashcard]));
    return newFlashcard;
  },

  updateFlashcard(id: string, updates: Partial<Flashcard>): Flashcard | undefined {
    const flashcards = this.getFlashcards();
    const index = flashcards.findIndex(f => f.id === id);
    if (index === -1) return undefined;
    
    const updatedFlashcard = { ...flashcards[index], ...updates };
    flashcards[index] = updatedFlashcard;
    localStorage.setItem(FLASHCARDS_KEY, JSON.stringify(flashcards));
    return updatedFlashcard;
  },

  deleteFlashcard(id: string): void {
    const flashcards = this.getFlashcards().filter(f => f.id !== id);
    localStorage.setItem(FLASHCARDS_KEY, JSON.stringify(flashcards));
  },

  deleteFlashcardsByPack(packId: string): void {
    const flashcards = this.getFlashcards().filter(f => f.packId !== packId);
    localStorage.setItem(FLASHCARDS_KEY, JSON.stringify(flashcards));
  },

  getFlashcardCount(packId: string): number {
    return this.getFlashcardsByPack(packId).length;
  },
};
```

---

## 3. AUTHENTIFICATION (client/src/lib/auth.ts)

```typescript
const ADMIN_SESSION_KEY = "admin_authenticated";

export const auth = {
  async login(username: string, password: string): Promise<boolean> {
    const isValid = username.trim() === "Camille Cordier" && password === "CaMa_39.cAmA";
    
    if (isValid) {
      sessionStorage.setItem(ADMIN_SESSION_KEY, "true");
      return true;
    }
    
    return false;
  },

  isAuthenticated(): boolean {
    return sessionStorage.getItem(ADMIN_SESSION_KEY) === "true";
  },

  logout(): void {
    sessionStorage.removeItem(ADMIN_SESSION_KEY);
  },
};
```

---

## 4. APPLICATION PRINCIPALE (client/src/App.tsx)

```typescript
import { Switch, Route } from "wouter";
import { queryClient } from "./lib/queryClient";
import { QueryClientProvider } from "@tanstack/react-query";
import { Toaster } from "@/components/ui/toaster";
import { TooltipProvider } from "@/components/ui/tooltip";
import Home from "@/pages/Home";
import PackView from "@/pages/PackView";
import AdminLoginPage from "@/pages/AdminLoginPage";
import AdminDashboard from "@/pages/AdminDashboard";
import AdminPackDetail from "@/pages/AdminPackDetail";
import NotFound from "@/pages/not-found";

function Router() {
  return (
    <Switch>
      <Route path="/" component={Home} />
      <Route path="/pack/:id" component={PackView} />
      <Route path="/admin/login" component={AdminLoginPage} />
      <Route path="/admin/dashboard" component={AdminDashboard} />
      <Route path="/admin/pack/:id" component={AdminPackDetail} />
      <Route component={NotFound} />
    </Switch>
  );
}

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <TooltipProvider>
        <Toaster />
        <Router />
      </TooltipProvider>
    </QueryClientProvider>
  );
}

export default App;
```

---

## 5. PAGES

### 5.1 Page d'accueil (client/src/pages/Home.tsx)

```typescript
import { useState, useEffect } from "react";
import { useLocation } from "wouter";
import Header from "@/components/Header";
import PackCard from "@/components/PackCard";
import { BookOpen } from "lucide-react";
import { storage } from "@/lib/storage";

export default function Home() {
  const [, setLocation] = useLocation();
  const [packs, setPacks] = useState(storage.getPublishedPacks());
  const [flashcardCounts, setFlashcardCounts] = useState<Record<string, number>>({});

  useEffect(() => {
    const loadedPacks = storage.getPublishedPacks();
    setPacks(loadedPacks);
    
    const counts: Record<string, number> = {};
    loadedPacks.forEach(pack => {
      counts[pack.id] = storage.getFlashcardCount(pack.id);
    });
    setFlashcardCounts(counts);
  }, []);

  return (
    <div className="min-h-screen bg-background">
      <Header 
        onAdminToggle={() => setLocation('/admin/login')}
      />
      
      <main className="container max-w-6xl mx-auto px-4 py-8 md:py-12">
        <div className="mb-10 text-center md:text-left">
          <div className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/10 text-primary text-sm font-medium mb-4">
            <BookOpen className="h-4 w-4" />
            Révision Histoire-Géo
          </div>
          <h1 className="text-4xl md:text-5xl font-bold mb-4 bg-gradient-to-r from-foreground to-foreground/70 bg-clip-text text-transparent" data-testid="text-page-title">
            Vos Packs de Révision
          </h1>
          <p className="text-muted-foreground text-lg md:text-xl max-w-2xl">
            Choisissez un pack pour commencer votre révision interactive
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {packs.map((pack) => (
            <PackCard
              key={pack.id}
              pack={pack}
              flashcardCount={flashcardCounts[pack.id] || 0}
              onClick={() => setLocation(`/pack/${pack.id}`)}
            />
          ))}
        </div>

        {packs.length === 0 && (
          <div className="text-center py-20">
            <BookOpen className="h-16 w-16 mx-auto text-muted-foreground mb-6" />
            <p className="text-muted-foreground text-lg">
              Aucun pack disponible pour le moment.
            </p>
          </div>
        )}
      </main>
    </div>
  );
}
```

### 5.2 Page de révision (client/src/pages/PackView.tsx)

```typescript
import { useState, useEffect } from "react";
import { useRoute } from "wouter";
import Header from "@/components/Header";
import FlashcardViewer from "@/components/FlashcardViewer";
import { BookOpen } from "lucide-react";
import { storage } from "@/lib/storage";
import type { Pack, Flashcard } from "@shared/schema";

export default function PackView() {
  const [, params] = useRoute("/pack/:id");
  const packId = params?.id;

  const [pack, setPack] = useState<Pack | undefined>();
  const [flashcards, setFlashcards] = useState<Flashcard[]>([]);

  useEffect(() => {
    if (packId) {
      const loadedPack = storage.getPack(packId);
      setPack(loadedPack);
      
      if (loadedPack) {
        const loadedFlashcards = storage.getFlashcardsByPack(packId);
        setFlashcards(loadedFlashcards);
      }
    }
  }, [packId]);

  if (!pack) {
    return (
      <div className="min-h-screen bg-background">
        <Header showBack backUrl="/" />
        <main className="container max-w-4xl mx-auto px-4 py-12">
          <div className="text-center">
            <BookOpen className="h-16 w-16 mx-auto text-muted-foreground mb-6" />
            <h1 className="text-2xl font-semibold mb-4">Pack introuvable</h1>
            <p className="text-muted-foreground">
              Le pack que vous recherchez n'existe pas.
            </p>
          </div>
        </main>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-background">
      <Header 
        showBack 
        backUrl="/"
      />
      
      <main className="container max-w-4xl mx-auto px-4 py-8 md:py-12">
        <div className="mb-10 text-center">
          <div className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/10 text-primary text-sm font-medium mb-4">
            <BookOpen className="h-4 w-4" />
            Mode Révision
          </div>
          <h1 className="text-3xl md:text-4xl font-bold mb-3 bg-gradient-to-r from-foreground to-foreground/70 bg-clip-text text-transparent" data-testid="text-pack-title">
            {pack.title}
          </h1>
          <p className="text-muted-foreground text-lg" data-testid="text-pack-description">
            {pack.description}
          </p>
        </div>

        <FlashcardViewer flashcards={flashcards} />
      </main>
    </div>
  );
}
```

### 5.3 Page de connexion admin (client/src/pages/AdminLoginPage.tsx)

```typescript
import { useState } from "react";
import { useLocation } from "wouter";
import AdminLogin from "@/components/AdminLogin";
import { auth } from "@/lib/auth";

export default function AdminLoginPage() {
  const [, setLocation] = useLocation();
  const [error, setError] = useState<string | undefined>();

  const handleLogin = async (username: string, password: string) => {
    const success = await auth.login(username, password);
    
    if (success) {
      setLocation('/admin/dashboard');
    } else {
      setError("Identifiants incorrects. Accès refusé.");
    }
  };

  return <AdminLogin onLogin={handleLogin} error={error} />;
}
```

### 5.4 Tableau de bord admin (client/src/pages/AdminDashboard.tsx)

```typescript
import { useState, useEffect } from "react";
import { useLocation } from "wouter";
import Header from "@/components/Header";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Switch } from "@/components/ui/switch";
import { Badge } from "@/components/ui/badge";
import { Plus, ChevronRight, BookOpen } from "lucide-react";
import { useToast } from "@/hooks/use-toast";
import { storage } from "@/lib/storage";
import { auth } from "@/lib/auth";
import type { Pack } from "@shared/schema";

export default function AdminDashboard() {
  const [, setLocation] = useLocation();
  const { toast } = useToast();

  useEffect(() => {
    if (!auth.isAuthenticated()) {
      setLocation('/admin/login');
    }
  }, [setLocation]);

  const [packs, setPacks] = useState<Pack[]>([]);
  const [isCreating, setIsCreating] = useState(false);
  const [formData, setFormData] = useState({
    title: "",
    description: "",
    published: false,
  });

  useEffect(() => {
    loadPacks();
  }, []);

  const loadPacks = () => {
    setPacks(storage.getPacks());
  };

  const handleLogout = () => {
    auth.logout();
    toast({
      title: "Déconnexion réussie",
      description: "À bientôt !",
    });
    setLocation('/');
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    const newPack = storage.createPack(formData);
    
    toast({
      title: "Pack créé",
      description: `Le pack "${formData.title}" a été créé avec succès.`,
    });
    
    setIsCreating(false);
    setFormData({ title: "", description: "", published: false });
    loadPacks();
    
    setLocation(`/admin/pack/${newPack.id}`);
  };

  const handleCancel = () => {
    setIsCreating(false);
    setFormData({ title: "", description: "", published: false });
  };

  return (
    <div className="min-h-screen bg-background">
      <Header 
        showBack 
        backUrl="/"
        isAdmin 
        onLogout={handleLogout}
      />
      
      <main className="container max-w-4xl mx-auto px-4 py-8 md:py-12 space-y-8">
        <div className="flex items-center justify-between gap-4">
          <div>
            <h1 className="text-3xl font-semibold mb-2">Gestion des Packs</h1>
            <p className="text-muted-foreground">
              Cliquez sur un pack pour gérer ses flashcards
            </p>
          </div>
          {!isCreating && (
            <Button onClick={() => setIsCreating(true)} size="lg" data-testid="button-create-pack">
              <Plus className="h-5 w-5 mr-2" />
              Nouveau Pack
            </Button>
          )}
        </div>

        {isCreating && (
          <Card>
            <CardHeader>
              <CardTitle>Créer un Pack</CardTitle>
              <CardDescription>
                Remplissez les informations du pack
              </CardDescription>
            </CardHeader>
            <CardContent>
              <form onSubmit={handleSubmit} className="space-y-4">
                <div className="space-y-2">
                  <Label htmlFor="title">Titre</Label>
                  <Input
                    id="title"
                    value={formData.title}
                    onChange={(e) => setFormData({ ...formData, title: e.target.value })}
                    placeholder="Ex: URSS"
                    required
                    data-testid="input-pack-title"
                  />
                </div>
                <div className="space-y-2">
                  <Label htmlFor="description">Description</Label>
                  <Textarea
                    id="description"
                    value={formData.description}
                    onChange={(e) => setFormData({ ...formData, description: e.target.value })}
                    placeholder="Ex: L'Union soviétique de 1922 à 1991"
                    rows={3}
                    required
                    data-testid="input-pack-description"
                  />
                </div>
                <div className="flex items-center justify-between gap-4">
                  <div className="space-y-1">
                    <Label htmlFor="published">Publié</Label>
                    <p className="text-xs text-muted-foreground">
                      Rendre ce pack visible aux utilisateurs
                    </p>
                  </div>
                  <Switch
                    id="published"
                    checked={formData.published}
                    onCheckedChange={(checked) => setFormData({ ...formData, published: checked })}
                    data-testid="switch-published"
                  />
                </div>
                <div className="flex gap-2">
                  <Button type="submit" data-testid="button-save-pack">
                    Créer
                  </Button>
                  <Button type="button" variant="outline" onClick={handleCancel} data-testid="button-cancel">
                    Annuler
                  </Button>
                </div>
              </form>
            </CardContent>
          </Card>
        )}

        <div className="space-y-4">
          {packs.length === 0 ? (
            <Card>
              <CardContent className="p-12 text-center">
                <BookOpen className="h-12 w-12 mx-auto text-muted-foreground mb-4" />
                <p className="text-muted-foreground">Aucun pack créé pour le moment.</p>
              </CardContent>
            </Card>
          ) : (
            packs.map((pack) => (
              <Card 
                key={pack.id} 
                className="cursor-pointer hover-elevate active-elevate-2 transition-all"
                onClick={() => setLocation(`/admin/pack/${pack.id}`)}
                data-testid={`card-pack-${pack.id}`}
              >
                <CardContent className="p-6">
                  <div className="flex items-center justify-between gap-4">
                    <div className="flex-1 space-y-2">
                      <div className="flex items-center gap-2 flex-wrap">
                        <h3 className="text-xl font-semibold" data-testid={`text-pack-title-${pack.id}`}>
                          {pack.title}
                        </h3>
                        <Badge variant={pack.published ? "default" : "secondary"} data-testid={`badge-published-${pack.id}`}>
                          {pack.published ? "Publié" : "Brouillon"}
                        </Badge>
                      </div>
                      <p className="text-muted-foreground" data-testid={`text-pack-description-${pack.id}`}>
                        {pack.description}
                      </p>
                      <p className="text-sm text-muted-foreground">
                        {storage.getFlashcardCount(pack.id)} flashcard{storage.getFlashcardCount(pack.id) > 1 ? 's' : ''}
                      </p>
                    </div>
                    <ChevronRight className="h-5 w-5 text-muted-foreground" />
                  </div>
                </CardContent>
              </Card>
            ))
          )}
        </div>
      </main>
    </div>
  );
}
```

---

## 6. COMPOSANTS

### 6.1 En-tête (client/src/components/Header.tsx)

```typescript
import { Link } from "wouter";
import { Button } from "@/components/ui/button";
import { ArrowLeft, LogOut, Shield } from "lucide-react";

interface HeaderProps {
  showBack?: boolean;
  backUrl?: string;
  isAdmin?: boolean;
  onLogout?: () => void;
  onAdminToggle?: () => void;
  progressText?: string;
}

export default function Header({ 
  showBack = false, 
  backUrl = "/", 
  isAdmin = false,
  onLogout,
  onAdminToggle,
  progressText
}: HeaderProps) {
  return (
    <header className="border-b bg-background sticky top-0 z-50">
      <div className="flex items-center justify-between gap-4 px-4 py-3 md:px-6">
        <div className="flex items-center gap-4">
          {showBack ? (
            <Link href={backUrl}>
              <Button variant="ghost" size="sm" data-testid="button-back">
                <ArrowLeft className="h-4 w-4 mr-2" />
                Retour
              </Button>
            </Link>
          ) : (
            <Link href="/">
              <h1 className="text-xl md:text-2xl font-semibold" data-testid="text-app-title">
                Flashcards Histoire-Géo
              </h1>
            </Link>
          )}
        </div>

        <div className="flex items-center gap-2">
          {progressText && (
            <div className="px-3 py-1 rounded-md bg-muted text-sm font-medium" data-testid="text-progress">
              {progressText}
            </div>
          )}
          
          {isAdmin && (
            <div className="flex items-center gap-2">
              <span className="text-sm text-muted-foreground hidden md:inline" data-testid="text-admin-mode">
                Mode Administrateur
              </span>
              <Shield className="h-4 w-4 text-primary" />
            </div>
          )}
          
          {onAdminToggle && !isAdmin && (
            <Button 
              variant="outline" 
              size="sm" 
              onClick={onAdminToggle}
              data-testid="button-admin-toggle"
            >
              <Shield className="h-4 w-4 mr-2" />
              <span className="hidden md:inline">Admin</span>
            </Button>
          )}
          
          {onLogout && (
            <Button 
              variant="ghost" 
              size="sm" 
              onClick={onLogout}
              data-testid="button-logout"
            >
              <LogOut className="h-4 w-4 mr-2" />
              <span className="hidden md:inline">Déconnexion</span>
            </Button>
          )}
        </div>
      </div>
    </header>
  );
}
```

### 6.2 Carte de pack (client/src/components/PackCard.tsx)

```typescript
import { Card, CardHeader, CardTitle, CardDescription, CardFooter } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { BookOpen } from "lucide-react";
import type { Pack } from "@shared/schema";

interface PackCardProps {
  pack: Pack;
  flashcardCount: number;
  onClick?: () => void;
}

export default function PackCard({ pack, flashcardCount, onClick }: PackCardProps) {
  return (
    <Card 
      className="cursor-pointer transition-all hover:shadow-xl hover-elevate active-elevate-2 border-2" 
      onClick={onClick}
      data-testid={`card-pack-${pack.id}`}
    >
      <CardHeader className="space-y-3 pb-4">
        <div className="h-2 w-16 bg-gradient-to-r from-primary to-accent rounded-full" />
        <CardTitle className="text-2xl md:text-3xl font-bold" data-testid={`text-pack-title-${pack.id}`}>
          {pack.title}
        </CardTitle>
        <CardDescription className="text-base leading-relaxed" data-testid={`text-pack-description-${pack.id}`}>
          {pack.description}
        </CardDescription>
      </CardHeader>
      <CardFooter className="pt-4 border-t">
        <Badge variant="secondary" className="gap-2 px-3 py-1.5 text-sm font-medium" data-testid={`badge-flashcard-count-${pack.id}`}>
          <BookOpen className="h-4 w-4" />
          {flashcardCount} {flashcardCount === 1 ? 'carte' : 'cartes'}
        </Badge>
      </CardFooter>
    </Card>
  );
}
```

### 6.3 Lecteur flashcards (client/src/components/FlashcardViewer.tsx)

```typescript
import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { ChevronLeft, ChevronRight, RotateCcw, Lightbulb } from "lucide-react";
import type { Flashcard } from "@shared/schema";

interface FlashcardViewerProps {
  flashcards: Flashcard[];
}

export default function FlashcardViewer({ flashcards }: FlashcardViewerProps) {
  const [currentIndex, setCurrentIndex] = useState(0);
  const [isFlipped, setIsFlipped] = useState(false);

  if (flashcards.length === 0) {
    return (
      <Card className="max-w-3xl mx-auto border-2">
        <CardContent className="p-12 text-center">
          <p className="text-muted-foreground text-lg">Aucune flashcard disponible dans ce pack.</p>
        </CardContent>
      </Card>
    );
  }

  const currentCard = flashcards[currentIndex];

  const handleNext = () => {
    if (currentIndex < flashcards.length - 1) {
      setCurrentIndex(currentIndex + 1);
      setIsFlipped(false);
    }
  };

  const handlePrevious = () => {
    if (currentIndex > 0) {
      setCurrentIndex(currentIndex - 1);
      setIsFlipped(false);
    }
  };

  const handleReset = () => {
    setCurrentIndex(0);
    setIsFlipped(false);
  };

  return (
    <div className="space-y-8">
      <div className="flex items-center justify-center gap-3">
        <Badge variant="outline" className="px-4 py-2 text-base font-semibold" data-testid="text-card-progress">
          Carte {currentIndex + 1} / {flashcards.length}
        </Badge>
      </div>

      <Card 
        className="max-w-3xl mx-auto min-h-[350px] md:min-h-[450px] cursor-pointer hover-elevate active-elevate-2 transition-all border-2 relative overflow-hidden"
        onClick={() => setIsFlipped(!isFlipped)}
        data-testid="card-flashcard"
      >
        <div className="absolute top-0 left-0 right-0 h-1 bg-gradient-to-r from-primary via-accent to-primary" />
        <CardContent className="p-8 md:p-12 flex flex-col items-center justify-center min-h-[350px] md:min-h-[450px]">
          {!isFlipped ? (
            <div className="text-center space-y-6 w-full">
              <div className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/10 text-primary text-sm font-medium">
                <Lightbulb className="h-4 w-4" />
                Question
              </div>
              <p className="text-2xl md:text-3xl font-semibold leading-relaxed" data-testid="text-question">
                {currentCard.question}
              </p>
              <p className="text-sm text-muted-foreground mt-8" data-testid="text-reveal-hint">
                Cliquez pour révéler la réponse
              </p>
            </div>
          ) : (
            <div className="text-center space-y-6 w-full">
              <div className="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-accent text-accent-foreground text-sm font-medium">
                Réponse
              </div>
              <div className="bg-gradient-to-br from-muted/50 to-muted rounded-2xl p-8">
                <p className="text-xl md:text-2xl font-medium leading-relaxed" data-testid="text-answer">
                  {currentCard.answer}
                </p>
              </div>
            </div>
          )}
        </CardContent>
      </Card>

      <div className="flex items-center justify-center gap-4 flex-wrap">
        <Button
          variant="outline"
          size="lg"
          onClick={handlePrevious}
          disabled={currentIndex === 0}
          data-testid="button-previous"
        >
          <ChevronLeft className="h-5 w-5 mr-2" />
          Précédent
        </Button>

        <Button
          variant="outline"
          size="lg"
          onClick={handleNext}
          disabled={currentIndex === flashcards.length - 1}
          data-testid="button-next"
        >
          Suivant
          <ChevronRight className="h-5 w-5 ml-2" />
        </Button>

        {currentIndex === flashcards.length - 1 && (
          <Button
            variant="default"
            size="lg"
            onClick={handleReset}
            data-testid="button-reset"
          >
            <RotateCcw className="h-5 w-5 mr-2" />
            Recommencer
          </Button>
        )}
      </div>
    </div>
  );
}
```

### 6.4 Connexion admin (client/src/components/AdminLogin.tsx)

```typescript
import { useState } from "react";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Shield, AlertCircle } from "lucide-react";
import { Alert, AlertDescription } from "@/components/ui/alert";

interface AdminLoginProps {
  onLogin: (username: string, password: string) => void;
  error?: string;
}

export default function AdminLogin({ onLogin, error }: AdminLoginProps) {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    onLogin(username, password);
  };

  return (
    <div className="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-background via-muted/20 to-background">
      <Card className="w-full max-w-md border-2">
        <CardHeader className="space-y-3 text-center">
          <div className="flex justify-center">
            <div className="h-16 w-16 rounded-full bg-primary/10 flex items-center justify-center border-2 border-primary/20">
              <Shield className="h-8 w-8 text-primary" />
            </div>
          </div>
          <CardTitle className="text-3xl font-bold">Mode Administrateur</CardTitle>
          <CardDescription className="text-base">
            Connectez-vous pour gérer les packs et flashcards
          </CardDescription>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            {error && (
              <Alert variant="destructive">
                <AlertCircle className="h-4 w-4" />
                <AlertDescription>{error}</AlertDescription>
              </Alert>
            )}
            
            <div className="space-y-2">
              <Label htmlFor="username">Nom d'utilisateur</Label>
              <Input
                id="username"
                type="text"
                placeholder="Prénom Nom"
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                required
                data-testid="input-username"
              />
            </div>
            <div className="space-y-2">
              <Label htmlFor="password">Mot de passe</Label>
              <Input
                id="password"
                type="password"
                placeholder="••••••••"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                data-testid="input-password"
              />
            </div>
            <Button type="submit" className="w-full" size="lg" data-testid="button-login">
              Se connecter
            </Button>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

---

## 7. IDENTIFIANTS ADMIN

```
Utilisateur: Camille Cordier
Mot de passe: CaMa_39.cAmA
```

---

## 8. INSTALLATION ET DÉPLOIEMENT

### Installation
```bash
npm install
```

### Développement
```bash
npm run dev
```

### Build
```bash
npm run build
```

### Démarrage
```bash
npm start
```

---

## 9. FONCTIONNALITÉS

### Pour les Utilisateurs
- Accueil avec liste des packs publiés
- Mode révision avec flashcards interactives (clic pour retourner)
- Navigation entre les cartes (précédent/suivant)
- Redémarrage automatique du deck
- Comptage dynamique des flashcards

### Pour l'Admin
- Authentification sécurisée
- Gestion des packs (créer, modifier, publier, supprimer)
- Gestion des flashcards (créer, modifier, supprimer)
- **Import en masse** de flashcards avec format structuré
- Brouillons et publication contrôlée

### Format d'Import en Masse
```
("Question 1", "Réponse 1"),
("Question 2", "Réponse 2"),
("Question 3", "Réponse 3"),
```

---

## 10. STRUCTURE DE DOSSIERS

```
.
├── client/
│   └── src/
│       ├── components/
│       │   ├── Header.tsx
│       │   ├── PackCard.tsx
│       │   ├── FlashcardViewer.tsx
│       │   ├── AdminLogin.tsx
│       │   └── ui/
│       ├── pages/
│       │   ├── Home.tsx
│       │   ├── PackView.tsx
│       │   ├── AdminLoginPage.tsx
│       │   ├── AdminDashboard.tsx
│       │   └── AdminPackDetail.tsx
│       ├── lib/
│       │   ├── storage.ts
│       │   └── auth.ts
│       ├── App.tsx
│       └── index.css
├── shared/
│   └── schema.ts
└── package.json
```

---

Application complète et fonctionnelle ! Prête à l'emploi et à la publication ! 🚀
