# 🎭 AI Drama Studio — Complete Project Code

> Copy every file below into Replit (or any editor). Each section shows the **file path** and the **full code** to paste into it.

---

## 🚀 HOW TO USE ON REPLIT (Easiest Way)

1. Go to **[replit.com](https://replit.com)** → Sign up free
2. Click **+ Create Repl** → Choose **Next.js** template
3. Delete all existing files
4. Create each file below using the paths shown
5. Add your API keys in Replit's **Secrets** tab (the 🔒 icon)
6. Click **Run** ✅

---

## 📁 FILE 1 — `package.json`
*(Root of project)*

```json
{
  "name": "ai-drama-studio",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "db:push": "prisma db push",
    "worker": "node workers/renderWorker.js"
  },
  "dependencies": {
    "@auth/prisma-adapter": "^1.6.0",
    "@prisma/client": "^5.17.0",
    "@aws-sdk/client-s3": "^3.600.0",
    "@aws-sdk/s3-request-presigner": "^3.600.0",
    "bullmq": "^5.12.0",
    "clsx": "^2.1.1",
    "elevenlabs": "^0.17.0",
    "googleapis": "^140.0.1",
    "ioredis": "^5.4.1",
    "lucide-react": "^0.408.0",
    "next": "14.2.5",
    "next-auth": "^4.24.7",
    "openai": "^4.55.0",
    "react": "^18",
    "react-dom": "^18",
    "replicate": "^0.32.1",
    "tailwind-merge": "^2.4.0",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "eslint": "^8",
    "eslint-config-next": "14.2.5",
    "postcss": "^8",
    "prisma": "^5.17.0",
    "tailwindcss": "^3.4.1",
    "typescript": "^5"
  }
}
```

---

## 📁 FILE 2 — `next.config.ts`

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "*.r2.cloudflarestorage.com" },
      { protocol: "https", hostname: "*.amazonaws.com" },
      { protocol: "https", hostname: "replicate.delivery" },
    ],
  },
};

export default nextConfig;
```

---

## 📁 FILE 3 — `tailwind.config.ts`

```typescript
import type { Config } from "tailwindcss";

const config: Config = {
  content: [
    "./src/pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./src/components/**/*.{js,ts,jsx,tsx,mdx}",
    "./src/app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        brand: {
          500: "#a855f7",
          600: "#9333ea",
        },
      },
    },
  },
  plugins: [],
};

export default config;
```

---

## 📁 FILE 4 — `tsconfig.json`

```json
{
  "compilerOptions": {
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## 📁 FILE 5 — `prisma/schema.prisma`
*(Database structure)*

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String    @unique
  emailVerified DateTime?
  image         String?
  createdAt     DateTime  @default(now())
  accounts      Account[]
  sessions      Session[]
  projects      Project[]
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Project {
  id          String   @id @default(cuid())
  userId      String
  title       String
  genre       String   @default("drama")
  length      String   @default("short")
  prompt      String   @db.Text
  script      Json?
  characters  Json?
  scenes      Json?
  videoUrl    String?
  status      String   @default("draft")
  youtubeId   String?
  instagramId String?
  scheduledAt DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

---

## 📁 FILE 6 — `src/app/globals.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .card {
    @apply bg-gray-900 border border-gray-800 rounded-2xl p-6;
  }
  .btn-primary {
    @apply bg-purple-600 hover:bg-purple-500 text-white font-semibold px-5 py-2.5 rounded-xl transition-colors;
  }
  .btn-secondary {
    @apply bg-gray-800 hover:bg-gray-700 text-gray-100 font-semibold px-5 py-2.5 rounded-xl transition-colors;
  }
  .input {
    @apply bg-gray-800 border border-gray-700 text-gray-100 rounded-xl px-4 py-2.5 w-full
           focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent;
  }
  .badge {
    @apply inline-flex items-center gap-1 text-xs font-medium px-2.5 py-1 rounded-full;
  }
}
```

---

## 📁 FILE 7 — `src/app/layout.tsx`

```typescript
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";
import { Providers } from "@/components/providers";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "AI Drama Studio",
  description: "Create and publish AI dramas to YouTube and Instagram",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className="dark">
      <body className={`${inter.className} bg-gray-950 text-gray-100 min-h-screen`}>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

---

## 📁 FILE 8 — `src/components/providers.tsx`

```typescript
"use client";
import { SessionProvider } from "next-auth/react";

export function Providers({ children }: { children: React.ReactNode }) {
  return <SessionProvider>{children}</SessionProvider>;
}
```

---

## 📁 FILE 9 — `src/lib/prisma.ts`
*(Database connection)*

```typescript
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({ log: ["query"] });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

---

## 📁 FILE 10 — `src/lib/auth.ts`
*(Login system)*

```typescript
export { authOptions } from "@/app/api/auth/[...nextauth]/route";
```

---

## 📁 FILE 11 — `src/lib/storage.ts`
*(File storage — Cloudflare R2)*

```typescript
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

export const r2 = new S3Client({
  region: "auto",
  endpoint: `https://${process.env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
});

export async function uploadBuffer(key: string, buffer: Buffer, contentType: string): Promise<string> {
  await r2.send(new PutObjectCommand({
    Bucket: process.env.R2_BUCKET_NAME!,
    Key: key,
    Body: buffer,
    ContentType: contentType,
  }));
  return `${process.env.R2_PUBLIC_URL}/${key}`;
}
```

---

## 📁 FILE 12 — `src/lib/openai.ts`
*(Script generation with GPT-4o)*

```typescript
import OpenAI from "openai";

export const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export interface ScriptScene {
  sceneNumber: number;
  setting: string;
  mood: string;
  imagePrompt: string;
  dialogue: Array<{
    character: string;
    line: string;
    emotion: string;
  }>;
}

export interface GeneratedScript {
  title: string;
  genre: string;
  synopsis: string;
  scenes: ScriptScene[];
  characters: Array<{
    name: string;
    description: string;
    voiceStyle: string;
  }>;
}

export async function generateScript(
  prompt: string,
  genre: string,
  length: "short" | "long"
): Promise<GeneratedScript> {
  const sceneCount = length === "short" ? 5 : 15;

  const response = await openai.chat.completions.create({
    model: "gpt-4o",
    response_format: { type: "json_object" },
    messages: [
      {
        role: "system",
        content: `You are a professional drama script writer for social media. 
        Create emotionally engaging, cinematic AI drama scripts.
        Always respond with valid JSON.`,
      },
      {
        role: "user",
        content: `Write a ${length} ${genre} drama with ${sceneCount} scenes based on: "${prompt}".
        
        Return JSON:
        {
          "title": "Drama title",
          "genre": "${genre}",
          "synopsis": "Brief synopsis",
          "characters": [{ "name": "", "description": "", "voiceStyle": "dramatic|calm|intense|warm" }],
          "scenes": [{
            "sceneNumber": 1,
            "setting": "Location",
            "mood": "tense|romantic|sad|triumphant|mysterious",
            "imagePrompt": "Detailed cinematic scene description for image generation",
            "dialogue": [{ "character": "", "line": "", "emotion": "angry|sad|happy|fearful" }]
          }]
        }`,
      },
    ],
  });

  return JSON.parse(response.choices[0].message.content!) as GeneratedScript;
}
```

---

## 📁 FILE 13 — `src/lib/elevenlabs.ts`
*(AI Voice generation)*

```typescript
import { ElevenLabsClient } from "elevenlabs";
import { uploadBuffer } from "./storage";

const client = new ElevenLabsClient({ apiKey: process.env.ELEVENLABS_API_KEY! });

const VOICE_STYLES: Record<string, string> = {
  dramatic: "21m00Tcm4TlvDq8ikWAM",
  calm:     "AZnzlk1XvdvUeBnXmlld",
  intense:  "EXAVITQu4vr4xnSDxMaL",
  warm:     "ErXwobaYiN019PkySvjV",
};

export async function generateVoiceLine(
  text: string,
  voiceStyle: string,
  projectId: string,
  sceneNum: number,
  lineNum: number
): Promise<string> {
  const voiceId = VOICE_STYLES[voiceStyle] ?? VOICE_STYLES.dramatic;

  const audioStream = await client.generate({
    voice: voiceId,
    text,
    model_id: "eleven_multilingual_v2",
    voice_settings: { stability: 0.5, similarity_boost: 0.8 },
  });

  const chunks: Buffer[] = [];
  for await (const chunk of audioStream) {
    chunks.push(Buffer.from(chunk));
  }
  const audioBuffer = Buffer.concat(chunks);
  const key = `projects/${projectId}/audio/scene-${sceneNum}-line-${lineNum}.mp3`;
  return uploadBuffer(key, audioBuffer, "audio/mpeg");
}
```

---

## 📁 FILE 14 — `src/lib/replicate.ts`
*(AI Scene image generation)*

```typescript
import Replicate from "replicate";
import { uploadBuffer } from "./storage";

const replicate = new Replicate({ auth: process.env.REPLICATE_API_TOKEN! });

export async function generateSceneImage(
  imagePrompt: string,
  sceneNumber: number,
  projectId: string
): Promise<string> {
  const output = await replicate.run(
    "stability-ai/sdxl:39ed52f2319f9b97738ab46e...latest",
    {
      input: {
        prompt: `Cinematic drama scene, 4K, high quality: ${imagePrompt}`,
        negative_prompt: "blurry, low quality, cartoon",
        width: 1280,
        height: 720,
        num_inference_steps: 30,
      },
    }
  ) as string[];

  const imageBuffer = Buffer.from(
    await (await fetch(output[0])).arrayBuffer()
  );
  const key = `projects/${projectId}/scenes/scene-${sceneNumber}.webp`;
  return uploadBuffer(key, imageBuffer, "image/webp");
}
```

---

## 📁 FILE 15 — `src/lib/youtube.ts`
*(YouTube upload)*

```typescript
import { google } from "googleapis";

export async function uploadToYouTube({
  videoUrl, title, description, tags, accessToken, refreshToken,
}: {
  videoUrl: string; title: string; description: string;
  tags: string[]; accessToken: string; refreshToken: string;
}) {
  const auth = new google.auth.OAuth2(
    process.env.GOOGLE_CLIENT_ID,
    process.env.GOOGLE_CLIENT_SECRET
  );
  auth.setCredentials({ access_token: accessToken, refresh_token: refreshToken });
  const youtube = google.youtube({ version: "v3", auth });

  const videoResponse = await fetch(videoUrl);
  const videoStream = videoResponse.body as unknown as NodeJS.ReadableStream;

  const res = await youtube.videos.insert({
    part: ["snippet", "status"],
    requestBody: {
      snippet: { title, description, tags, categoryId: "24" },
      status: { privacyStatus: "public" },
    },
    media: { mimeType: "video/mp4", body: videoStream },
  });

  return res.data.id!;
}
```

---

## 📁 FILE 16 — `src/lib/instagram.ts`
*(Instagram Reels upload)*

```typescript
const BASE = "https://graph.facebook.com/v19.0";

async function sleep(ms: number) {
  return new Promise((r) => setTimeout(r, ms));
}

async function pollMediaStatus(containerId: string, accessToken: string): Promise<void> {
  for (let i = 0; i < 20; i++) {
    await sleep(5000);
    const res = await fetch(
      `${BASE}/${containerId}?fields=status_code&access_token=${accessToken}`
    ).then((r) => r.json());
    if (res.status_code === "FINISHED") return;
    if (res.status_code === "ERROR") throw new Error("Instagram media processing failed");
  }
  throw new Error("Instagram processing timeout");
}

export async function uploadToInstagram({
  videoUrl, caption, accessToken, igUserId,
}: {
  videoUrl: string; caption: string; accessToken: string; igUserId: string;
}) {
  const container = await fetch(`${BASE}/${igUserId}/media`, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({
      media_type: "REELS",
      video_url: videoUrl,
      caption,
      share_to_feed: "true",
      access_token: accessToken,
    }),
  }).then((r) => r.json());

  if (container.error) throw new Error(container.error.message);
  await pollMediaStatus(container.id, accessToken);

  const publish = await fetch(`${BASE}/${igUserId}/media_publish`, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({ creation_id: container.id, access_token: accessToken }),
  }).then((r) => r.json());

  if (publish.error) throw new Error(publish.error.message);
  return publish.id as string;
}
```

---

## 📁 FILE 17 — `src/lib/queues.ts`
*(Background job queues)*

```typescript
import { Queue } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis(process.env.REDIS_URL!, { maxRetriesPerRequest: null });

export const uploadQueue = new Queue("uploads", { connection });
export const renderQueue = new Queue("renders", { connection });
export { connection };
```

---

## 📁 FILE 18 — `src/app/api/auth/[...nextauth]/route.ts`
*(Login with Google)*

```typescript
import NextAuth, { type NextAuthOptions } from "next-auth";
import GoogleProvider from "next-auth/providers/google";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/prisma";

export const authOptions: NextAuthOptions = {
  adapter: PrismaAdapter(prisma) as any,
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      authorization: {
        params: {
          scope: [
            "openid", "email", "profile",
            "https://www.googleapis.com/auth/youtube.upload",
            "https://www.googleapis.com/auth/youtube",
          ].join(" "),
          access_type: "offline",
          prompt: "consent",
        },
      },
    }),
  ],
  callbacks: {
    session: async ({ session, user }) => {
      if (session.user) (session.user as any).id = user.id;
      return session;
    },
  },
  pages: { signIn: "/api/auth/signin" },
};

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

---

## 📁 FILE 19 — `src/app/api/script/route.ts`
*(Generate script from your idea)*

```typescript
import { NextRequest, NextResponse } from "next/server";
import { generateScript } from "@/lib/openai";
import { prisma } from "@/lib/prisma";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { z } from "zod";

const schema = z.object({
  prompt: z.string().min(10).max(500),
  genre: z.enum(["drama", "thriller", "romance", "comedy", "horror", "sci-fi"]),
  length: z.enum(["short", "long"]),
  projectId: z.string().optional(),
});

export async function POST(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const body = schema.safeParse(await req.json());
  if (!body.success) return NextResponse.json({ error: body.error.flatten() }, { status: 400 });

  const { prompt, genre, length, projectId } = body.data;
  const script = await generateScript(prompt, genre, length);

  const user = await prisma.user.findUnique({ where: { email: session.user.email } });
  const project = projectId
    ? await prisma.project.update({
        where: { id: projectId, userId: user!.id },
        data: { script, characters: script.characters, title: script.title },
      })
    : await prisma.project.create({
        data: { userId: user!.id, title: script.title, genre, length, prompt, script, characters: script.characters },
      });

  return NextResponse.json({ script, projectId: project.id });
}
```

---

## 📁 FILE 20 — `src/app/api/voice/route.ts`
*(Generate character voices)*

```typescript
import { NextRequest, NextResponse } from "next/server";
import { generateVoiceLine } from "@/lib/elevenlabs";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { z } from "zod";

const schema = z.object({
  projectId: z.string(),
  text: z.string(),
  voiceStyle: z.enum(["dramatic", "calm", "intense", "warm"]),
  sceneNumber: z.number(),
  lineNumber: z.number(),
});

export async function POST(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const body = schema.safeParse(await req.json());
  if (!body.success) return NextResponse.json({ error: body.error.flatten() }, { status: 400 });

  const { projectId, text, voiceStyle, sceneNumber, lineNumber } = body.data;
  const audioUrl = await generateVoiceLine(text, voiceStyle, projectId, sceneNumber, lineNumber);
  return NextResponse.json({ audioUrl });
}
```

---

## 📁 FILE 21 — `src/app/api/scenes/route.ts`
*(Generate scene images)*

```typescript
import { NextRequest, NextResponse } from "next/server";
import { generateSceneImage } from "@/lib/replicate";
import { prisma } from "@/lib/prisma";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { z } from "zod";

const schema = z.object({
  projectId: z.string(),
  imagePrompt: z.string(),
  sceneNumber: z.number(),
});

export async function POST(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const body = schema.safeParse(await req.json());
  if (!body.success) return NextResponse.json({ error: body.error.flatten() }, { status: 400 });

  const { projectId, imagePrompt, sceneNumber } = body.data;
  const imageUrl = await generateSceneImage(imagePrompt, sceneNumber, projectId);

  const project = await prisma.project.findUnique({ where: { id: projectId } });
  const scenes = (project?.scenes as any[]) ?? [];
  scenes[sceneNumber - 1] = { sceneNumber, imageUrl };

  await prisma.project.update({ where: { id: projectId }, data: { scenes } });
  return NextResponse.json({ imageUrl, sceneNumber });
}
```

---

## 📁 FILE 22 — `src/app/api/render/route.ts`
*(Queue video rendering)*

```typescript
import { NextRequest, NextResponse } from "next/server";
import { renderQueue } from "@/lib/queues";
import { prisma } from "@/lib/prisma";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";

export async function POST(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const { projectId } = await req.json();
  const project = await prisma.project.findUnique({ where: { id: projectId } });
  if (!project) return NextResponse.json({ error: "Project not found" }, { status: 404 });

  const job = await renderQueue.add("render-video", { projectId }, {
    attempts: 3,
    backoff: { type: "exponential", delay: 5000 },
  });

  await prisma.project.update({ where: { id: projectId }, data: { status: "generating" } });
  return NextResponse.json({ jobId: job.id, status: "queued" });
}

export async function GET(req: NextRequest) {
  const { searchParams } = new URL(req.url);
  const projectId = searchParams.get("projectId");
  const project = await prisma.project.findUnique({
    where: { id: projectId! },
    select: { status: true, videoUrl: true },
  });
  return NextResponse.json(project);
}
```

---

## 📁 FILE 23 — `src/app/api/upload/youtube/route.ts`
*(Publish to YouTube)*

```typescript
import { NextRequest, NextResponse } from "next/server";
import { uploadToYouTube } from "@/lib/youtube";
import { prisma } from "@/lib/prisma";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { z } from "zod";

const schema = z.object({
  projectId: z.string(),
  title: z.string(),
  description: z.string(),
  tags: z.array(z.string()),
  scheduledAt: z.string().optional(),
});

export async function POST(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const body = schema.safeParse(await req.json());
  if (!body.success) return NextResponse.json({ error: body.error.flatten() }, { status: 400 });

  const { projectId, title, description, tags, scheduledAt } = body.data;
  const project = await prisma.project.findUnique({ where: { id: projectId } });
  if (!project?.videoUrl) return NextResponse.json({ error: "Video not rendered yet" }, { status: 400 });

  const account = await prisma.account.findFirst({
    where: { userId: project.userId, provider: "google" },
  });
  if (!account?.access_token) return NextResponse.json({ error: "Google not connected" }, { status: 400 });

  if (scheduledAt) {
    const { uploadQueue } = await import("@/lib/queues");
    await uploadQueue.add("youtube-upload", { projectId, title, description, tags },
      { delay: new Date(scheduledAt).getTime() - Date.now() });
    return NextResponse.json({ status: "scheduled", scheduledAt });
  }

  const youtubeId = await uploadToYouTube({
    videoUrl: project.videoUrl, title, description, tags,
    accessToken: account.access_token,
    refreshToken: account.refresh_token!,
  });

  await prisma.project.update({ where: { id: projectId }, data: { youtubeId, status: "published" } });
  return NextResponse.json({ youtubeId, youtubeUrl: `https://youtube.com/watch?v=${youtubeId}` });
}
```

---

## 📁 FILE 24 — `src/app/api/upload/instagram/route.ts`
*(Publish to Instagram)*

```typescript
import { NextRequest, NextResponse } from "next/server";
import { uploadToInstagram } from "@/lib/instagram";
import { prisma } from "@/lib/prisma";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { z } from "zod";

const schema = z.object({
  projectId: z.string(),
  caption: z.string().max(2200),
  igUserId: z.string(),
});

export async function POST(req: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const body = schema.safeParse(await req.json());
  if (!body.success) return NextResponse.json({ error: body.error.flatten() }, { status: 400 });

  const { projectId, caption, igUserId } = body.data;
  const project = await prisma.project.findUnique({ where: { id: projectId } });
  if (!project?.videoUrl) return NextResponse.json({ error: "Video not rendered yet" }, { status: 400 });

  const account = await prisma.account.findFirst({
    where: { userId: project.userId, provider: "instagram" },
  });
  if (!account?.access_token) return NextResponse.json({ error: "Instagram not connected" }, { status: 400 });

  const instagramId = await uploadToInstagram({
    videoUrl: project.videoUrl, caption,
    accessToken: account.access_token, igUserId,
  });

  await prisma.project.update({ where: { id: projectId }, data: { instagramId, status: "published" } });
  return NextResponse.json({ instagramId, instagramUrl: `https://instagram.com/p/${instagramId}` });
}
```

---

## 📁 FILE 25 — `src/app/page.tsx`
*(Home / Landing page)*

```typescript
import Link from "next/link";
import { Sparkles, Play, Upload, Zap } from "lucide-react";

export default function HomePage() {
  return (
    <main className="min-h-screen bg-gray-950 flex flex-col">
      {/* Nav */}
      <nav className="flex items-center justify-between px-8 py-5 border-b border-white/5">
        <div className="flex items-center gap-2 font-bold text-xl">
          <Sparkles className="text-purple-400 w-6 h-6" />
          <span>AI Drama Studio</span>
        </div>
        <div className="flex gap-4">
          <Link href="/dashboard" className="btn-secondary text-sm">Dashboard</Link>
          <Link href="/create" className="btn-primary text-sm">Start Creating</Link>
        </div>
      </nav>

      {/* Hero */}
      <section className="flex-1 flex flex-col items-center justify-center text-center px-6 py-20">
        <h1 className="text-5xl md:text-7xl font-black tracking-tight mb-6 max-w-4xl">
          Create Cinematic{" "}
          <span className="bg-gradient-to-r from-purple-400 to-pink-400 bg-clip-text text-transparent">
            AI Dramas
          </span>{" "}
          in Minutes
        </h1>
        <p className="text-xl text-gray-400 max-w-2xl mb-10">
          Write a prompt. AI generates the script, voices every character, creates the scenes,
          and publishes directly to YouTube & Instagram.
        </p>
        <div className="flex gap-4 flex-wrap justify-center">
          <Link href="/create" className="btn-primary text-lg px-8 py-3 flex items-center gap-2">
            <Zap className="w-5 h-5" /> Create a Drama
          </Link>
          <Link href="/dashboard" className="btn-secondary text-lg px-8 py-3 flex items-center gap-2">
            <Play className="w-5 h-5" /> My Projects
          </Link>
        </div>
      </section>

      {/* Features */}
      <section className="grid md:grid-cols-3 gap-6 px-8 pb-20 max-w-5xl mx-auto w-full">
        {[
          { icon: Sparkles, title: "AI Script Generation", desc: "GPT-4o writes dramatic scripts from your one-line idea." },
          { icon: Play, title: "Voice & Scenes", desc: "ElevenLabs voices characters. SDXL paints every scene." },
          { icon: Upload, title: "Auto Publishing", desc: "Publish directly to YouTube and Instagram Reels." },
        ].map((f) => (
          <div key={f.title} className="card">
            <f.icon className="w-8 h-8 text-purple-400 mb-3" />
            <h3 className="font-bold text-lg mb-2">{f.title}</h3>
            <p className="text-gray-400 text-sm">{f.desc}</p>
          </div>
        ))}
      </section>
    </main>
  );
}
```

---

## 📁 FILE 26 — `src/app/dashboard/page.tsx`
*(Your projects page)*

```typescript
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { prisma } from "@/lib/prisma";
import Link from "next/link";
import { Plus, Film, Clock } from "lucide-react";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await getServerSession(authOptions);
  if (!session?.user?.email) redirect("/api/auth/signin");

  const projects = await prisma.project.findMany({
    where: { user: { email: session.user.email } },
    orderBy: { updatedAt: "desc" },
  });

  const statusColors: Record<string, string> = {
    draft:      "bg-gray-700 text-gray-300",
    generating: "bg-yellow-900 text-yellow-300",
    rendered:   "bg-blue-900 text-blue-300",
    published:  "bg-green-900 text-green-300",
  };

  return (
    <main className="max-w-6xl mx-auto px-6 py-10">
      <div className="flex items-center justify-between mb-10">
        <div>
          <h1 className="text-3xl font-black">Your Dramas</h1>
          <p className="text-gray-400 mt-1">Manage and publish your AI drama projects</p>
        </div>
        <Link href="/create" className="btn-primary flex items-center gap-2">
          <Plus className="w-4 h-4" /> New Drama
        </Link>
      </div>

      {projects.length === 0 ? (
        <div className="card text-center py-20">
          <Film className="w-12 h-12 text-gray-600 mx-auto mb-4" />
          <p className="text-gray-400 text-lg">No dramas yet.</p>
          <Link href="/create" className="btn-primary mt-4 inline-flex">Create your first drama</Link>
        </div>
      ) : (
        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-5">
          {projects.map((p) => (
            <div key={p.id} className="card flex flex-col gap-3 hover:border-purple-800 transition-colors">
              <div className="flex items-start justify-between">
                <h3 className="font-bold text-lg">{p.title}</h3>
                <span className={`badge ${statusColors[p.status] ?? "bg-gray-700 text-gray-300"}`}>
                  {p.status}
                </span>
              </div>
              <p className="text-gray-400 text-sm capitalize">{p.genre} · {p.length}</p>
              <p className="text-gray-500 text-xs flex items-center gap-1">
                <Clock className="w-3.5 h-3.5" />
                {new Date(p.updatedAt).toLocaleDateString()}
              </p>
              <div className="flex gap-2 mt-auto pt-3 border-t border-gray-800">
                <Link href={`/create?projectId=${p.id}`} className="btn-secondary text-sm flex-1 text-center">
                  Edit
                </Link>
                {p.videoUrl && (
                  <Link href={`/publish?projectId=${p.id}`} className="btn-primary text-sm flex-1 text-center">
                    Publish
                  </Link>
                )}
              </div>
            </div>
          ))}
        </div>
      )}
    </main>
  );
}
```

---

## 📁 FILE 27 — `src/app/create/page.tsx`
*(4-step drama creation wizard)*

```typescript
"use client";
import { useState } from "react";
import { Sparkles, Mic, Image, Video, ChevronRight, ChevronLeft, Loader2 } from "lucide-react";

type Step = "prompt" | "script" | "scenes" | "preview";

const STEPS = [
  { id: "prompt" as Step,  label: "Your Idea",       icon: Sparkles },
  { id: "script" as Step,  label: "Script & Voices", icon: Mic },
  { id: "scenes" as Step,  label: "Scene Images",    icon: Image },
  { id: "preview" as Step, label: "Render & Publish", icon: Video },
];

export default function CreatePage() {
  const [step, setStep] = useState<Step>("prompt");
  const [loading, setLoading] = useState(false);
  const [projectId, setProjectId] = useState<string | null>(null);
  const [script, setScript] = useState<any>(null);
  const [form, setForm] = useState({ prompt: "", genre: "drama", length: "short" as "short" | "long" });

  const currentIdx = STEPS.findIndex((s) => s.id === step);

  async function handleGenerateScript() {
    setLoading(true);
    try {
      const res = await fetch("/api/script", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(form),
      });
      const data = await res.json();
      setScript(data.script);
      setProjectId(data.projectId);
      setStep("script");
    } finally { setLoading(false); }
  }

  async function handleRender() {
    if (!projectId) return;
    setLoading(true);
    try {
      await fetch("/api/render", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ projectId }),
      });
      setStep("preview");
    } finally { setLoading(false); }
  }

  return (
    <main className="max-w-4xl mx-auto px-6 py-10">
      <h1 className="text-3xl font-black mb-2">Create a Drama</h1>
      <p className="text-gray-400 mb-8">Describe your idea and AI handles the rest</p>

      {/* Steps */}
      <div className="flex items-center gap-2 mb-10 overflow-x-auto pb-2">
        {STEPS.map((s, i) => {
          const Icon = s.icon;
          const active = s.id === step;
          const done = i < currentIdx;
          return (
            <div key={s.id} className="flex items-center gap-2">
              <div className={`flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-medium transition-colors
                ${active ? "bg-purple-600 text-white" : done ? "bg-purple-900/30 text-purple-400" : "bg-gray-800 text-gray-500"}`}>
                <Icon className="w-4 h-4" />{s.label}
              </div>
              {i < STEPS.length - 1 && <ChevronRight className="w-4 h-4 text-gray-600 shrink-0" />}
            </div>
          );
        })}
      </div>

      {/* STEP 1: Prompt */}
      {step === "prompt" && (
        <div className="card space-y-6">
          <div>
            <label className="text-sm font-medium text-gray-300 mb-2 block">Your Drama Idea *</label>
            <textarea
              className="input resize-none h-28"
              placeholder="e.g. A struggling actress discovers her co-star has been stealing her scripts..."
              value={form.prompt}
              onChange={(e) => setForm({ ...form, prompt: e.target.value })}
            />
          </div>
          <div className="grid grid-cols-2 gap-4">
            <div>
              <label className="text-sm font-medium text-gray-300 mb-2 block">Genre</label>
              <select className="input" value={form.genre} onChange={(e) => setForm({ ...form, genre: e.target.value })}>
                {["drama", "thriller", "romance", "comedy", "horror", "sci-fi"].map((g) => (
                  <option key={g} value={g}>{g.charAt(0).toUpperCase() + g.slice(1)}</option>
                ))}
              </select>
            </div>
            <div>
              <label className="text-sm font-medium text-gray-300 mb-2 block">Length</label>
              <div className="flex gap-2">
                {(["short", "long"] as const).map((l) => (
                  <button key={l} onClick={() => setForm({ ...form, length: l })}
                    className={`flex-1 py-2.5 rounded-xl text-sm font-medium transition-colors
                      ${form.length === l ? "bg-purple-600 text-white" : "bg-gray-800 text-gray-400"}`}>
                    {l === "short" ? "Short (5 scenes)" : "Long (15 scenes)"}
                  </button>
                ))}
              </div>
            </div>
          </div>
          <button onClick={handleGenerateScript} disabled={!form.prompt.trim() || loading}
            className="btn-primary w-full flex items-center justify-center gap-2 py-3">
            {loading ? <Loader2 className="w-5 h-5 animate-spin" /> : <Sparkles className="w-5 h-5" />}
            {loading ? "Generating Script..." : "Generate Script with AI"}
          </button>
        </div>
      )}

      {/* STEP 2: Script */}
      {step === "script" && script && (
        <div className="space-y-6">
          <div className="card">
            <h2 className="text-xl font-bold mb-1">{script.title}</h2>
            <p className="text-gray-400 text-sm mb-4">{script.synopsis}</p>
            <div className="flex gap-2 flex-wrap">
              {script.characters?.map((c: any) => (
                <span key={c.name} className="badge bg-purple-900/40 text-purple-300">
                  {c.name} · {c.voiceStyle}
                </span>
              ))}
            </div>
          </div>
          <div className="space-y-4 max-h-96 overflow-y-auto pr-2">
            {script.scenes?.map((scene: any) => (
              <div key={scene.sceneNumber} className="card">
                <div className="flex items-center gap-2 mb-3">
                  <span className="badge bg-gray-700 text-gray-300">Scene {scene.sceneNumber}</span>
                  <span className="badge bg-blue-900/40 text-blue-300">{scene.mood}</span>
                  <span className="text-gray-500 text-sm">{scene.setting}</span>
                </div>
                {scene.dialogue?.map((d: any, i: number) => (
                  <div key={i} className="flex gap-3">
                    <span className="text-purple-400 font-semibold text-sm w-24 shrink-0">{d.character}</span>
                    <span className="text-gray-300 text-sm">"{d.line}"</span>
                  </div>
                ))}
              </div>
            ))}
          </div>
          <div className="flex gap-3">
            <button onClick={() => setStep("prompt")} className="btn-secondary flex items-center gap-2">
              <ChevronLeft className="w-4 h-4" /> Back
            </button>
            <button onClick={() => setStep("scenes")} className="btn-primary flex-1 flex items-center justify-center gap-2">
              Generate Scene Images <ChevronRight className="w-4 h-4" />
            </button>
          </div>
        </div>
      )}

      {/* STEP 3: Scenes */}
      {step === "scenes" && (
        <div className="card space-y-6">
          <p className="text-gray-400">Scene images will be generated with Stable Diffusion XL for each scene.</p>
          <div className="grid grid-cols-3 gap-3">
            {script?.scenes?.map((scene: any) => (
              <div key={scene.sceneNumber} className="aspect-video bg-gray-800 rounded-xl flex items-center justify-center border border-gray-700">
                <span className="text-gray-500 text-xs">Scene {scene.sceneNumber}</span>
              </div>
            ))}
          </div>
          <div className="flex gap-3">
            <button onClick={() => setStep("script")} className="btn-secondary flex items-center gap-2">
              <ChevronLeft className="w-4 h-4" /> Back
            </button>
            <button onClick={handleRender} disabled={loading} className="btn-primary flex-1 flex items-center justify-center gap-2">
              {loading ? <Loader2 className="w-5 h-5 animate-spin" /> : <Video className="w-5 h-5" />}
              {loading ? "Queuing Render..." : "Render Video"}
            </button>
          </div>
        </div>
      )}

      {/* STEP 4: Preview */}
      {step === "preview" && (
        <div className="card text-center space-y-6 py-12">
          <div className="w-16 h-16 bg-green-900/40 rounded-full flex items-center justify-center mx-auto">
            <Video className="w-8 h-8 text-green-400" />
          </div>
          <h2 className="text-2xl font-bold">Render Queued! 🎬</h2>
          <p className="text-gray-400">Your video is being rendered. This takes 5–15 minutes.</p>
          <a href={`/publish?projectId=${projectId}`} className="btn-primary inline-flex items-center gap-2 mx-auto">
            Go to Publish Page
          </a>
        </div>
      )}
    </main>
  );
}
```

---

## 📁 FILE 28 — `src/app/publish/page.tsx`
*(Publish to YouTube & Instagram)*

```typescript
"use client";
import { useState, useEffect, Suspense } from "react";
import { useSearchParams } from "next/navigation";
import { Youtube, Instagram, Calendar, Loader2, CheckCircle } from "lucide-react";

function PublishContent() {
  const params = useSearchParams();
  const projectId = params.get("projectId");
  const [status, setStatus] = useState("loading");
  const [videoUrl, setVideoUrl] = useState<string | null>(null);
  const [ytForm, setYtForm] = useState({ title: "", description: "", tags: "", scheduledAt: "" });
  const [igForm, setIgForm] = useState({ caption: "", igUserId: "" });
  const [loading, setLoading] = useState<"yt" | "ig" | null>(null);
  const [published, setPublished] = useState<{ yt?: string; ig?: string }>({});

  useEffect(() => {
    if (!projectId) return;
    const poll = setInterval(async () => {
      const res = await fetch(`/api/render?projectId=${projectId}`).then((r) => r.json());
      setStatus(res.status);
      if (res.videoUrl) { setVideoUrl(res.videoUrl); clearInterval(poll); }
    }, 5000);
    return () => clearInterval(poll);
  }, [projectId]);

  async function publishYouTube() {
    setLoading("yt");
    try {
      const res = await fetch("/api/upload/youtube", {
        method: "POST", headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          projectId, title: ytForm.title, description: ytForm.description,
          tags: ytForm.tags.split(",").map((t) => t.trim()),
          scheduledAt: ytForm.scheduledAt || undefined,
        }),
      }).then((r) => r.json());
      setPublished((p) => ({ ...p, yt: res.youtubeUrl }));
    } finally { setLoading(null); }
  }

  async function publishInstagram() {
    setLoading("ig");
    try {
      const res = await fetch("/api/upload/instagram", {
        method: "POST", headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ projectId, caption: igForm.caption, igUserId: igForm.igUserId }),
      }).then((r) => r.json());
      setPublished((p) => ({ ...p, ig: res.instagramUrl }));
    } finally { setLoading(null); }
  }

  if (!videoUrl) {
    return (
      <div className="card text-center py-20">
        <Loader2 className="w-10 h-10 text-purple-400 animate-spin mx-auto mb-4" />
        <p className="text-gray-300 font-semibold">Rendering your video...</p>
        <p className="text-gray-500 text-sm mt-1">Status: {status}. This may take 5–15 minutes.</p>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <div className="card">
        <h2 className="font-bold text-lg mb-3">Your Video is Ready! 🎉</h2>
        <video src={videoUrl} controls className="w-full rounded-xl" />
      </div>

      {/* YouTube */}
      <div className="card space-y-4">
        <div className="flex items-center gap-2">
          <Youtube className="w-6 h-6 text-red-500" />
          <h2 className="font-bold text-lg">Publish to YouTube</h2>
          {published.yt && <CheckCircle className="w-5 h-5 text-green-400 ml-auto" />}
        </div>
        {published.yt ? (
          <a href={published.yt} target="_blank" className="text-purple-400 hover:underline">{published.yt}</a>
        ) : (
          <>
            <input className="input" placeholder="Video title" value={ytForm.title} onChange={(e) => setYtForm({ ...ytForm, title: e.target.value })} />
            <textarea className="input resize-none h-20" placeholder="Description" value={ytForm.description} onChange={(e) => setYtForm({ ...ytForm, description: e.target.value })} />
            <input className="input" placeholder="Tags (comma separated)" value={ytForm.tags} onChange={(e) => setYtForm({ ...ytForm, tags: e.target.value })} />
            <div className="flex items-center gap-2">
              <Calendar className="w-4 h-4 text-gray-400" />
              <input type="datetime-local" className="input" value={ytForm.scheduledAt} onChange={(e) => setYtForm({ ...ytForm, scheduledAt: e.target.value })} />
            </div>
            <button onClick={publishYouTube} disabled={loading === "yt"} className="btn-primary w-full flex items-center justify-center gap-2">
              {loading === "yt" ? <Loader2 className="w-4 h-4 animate-spin" /> : <Youtube className="w-4 h-4" />}
              {ytForm.scheduledAt ? "Schedule on YouTube" : "Publish to YouTube"}
            </button>
          </>
        )}
      </div>

      {/* Instagram */}
      <div className="card space-y-4">
        <div className="flex items-center gap-2">
          <Instagram className="w-6 h-6 text-pink-500" />
          <h2 className="font-bold text-lg">Publish as Instagram Reel</h2>
          {published.ig && <CheckCircle className="w-5 h-5 text-green-400 ml-auto" />}
        </div>
        {published.ig ? (
          <a href={published.ig} target="_blank" className="text-purple-400 hover:underline">{published.ig}</a>
        ) : (
          <>
            <textarea className="input resize-none h-20" placeholder="Caption" value={igForm.caption} onChange={(e) => setIgForm({ ...igForm, caption: e.target.value })} />
            <input className="input" placeholder="Your Instagram User ID" value={igForm.igUserId} onChange={(e) => setIgForm({ ...igForm, igUserId: e.target.value })} />
            <button onClick={publishInstagram} disabled={loading === "ig"}
              className="btn-primary w-full flex items-center justify-center gap-2 bg-gradient-to-r from-purple-600 to-pink-600 hover:from-purple-500 hover:to-pink-500">
              {loading === "ig" ? <Loader2 className="w-4 h-4 animate-spin" /> : <Instagram className="w-4 h-4" />}
              Publish to Instagram
            </button>
          </>
        )}
      </div>
    </div>
  );
}

export default function PublishPage() {
  return (
    <main className="max-w-3xl mx-auto px-6 py-10">
      <h1 className="text-3xl font-black mb-2">Publish</h1>
      <p className="text-gray-400 mb-8">Upload your drama to YouTube and Instagram</p>
      <Suspense fallback={<div className="card text-center py-10"><Loader2 className="animate-spin mx-auto" /></div>}>
        <PublishContent />
      </Suspense>
    </main>
  );
}
```

---

## 📁 FILE 29 — `workers/renderWorker.js`
*(Background video renderer — runs separately)*

```javascript
import { Worker } from "bullmq";
import IORedis from "ioredis";
import { execSync } from "child_process";
import { writeFileSync, mkdirSync, createReadStream } from "fs";
import path from "path";
import { PrismaClient } from "@prisma/client";
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const connection = new IORedis(process.env.REDIS_URL, { maxRetriesPerRequest: null });
const prisma = new PrismaClient();
const r2 = new S3Client({
  region: "auto",
  endpoint: `https://${process.env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  },
});

new Worker("renders", async (job) => {
  const { projectId } = job.data;
  const project = await prisma.project.findUnique({ where: { id: projectId } });
  const script = project.script;
  const scenes = project.scenes ?? [];
  const tmpDir = `/tmp/drama-${projectId}`;
  mkdirSync(tmpDir, { recursive: true });

  const concatLines = [];
  for (let i = 0; i < script.scenes.length; i++) {
    const scene = script.scenes[i];
    const imgUrl = scenes[i]?.imageUrl;
    const dialogueDuration = scene.dialogue.length * 3;
    const imgPath = path.join(tmpDir, `scene-${i + 1}.jpg`);
    execSync(`curl -s -o "${imgPath}" "${imgUrl}"`);
    concatLines.push(`file '${imgPath}'`);
    concatLines.push(`duration ${dialogueDuration}`);
  }

  const concatFile = path.join(tmpDir, "concat.txt");
  writeFileSync(concatFile, concatLines.join("\n"));
  const outputPath = path.join(tmpDir, "output.mp4");

  execSync(
    `ffmpeg -y -f concat -safe 0 -i "${concatFile}" ` +
    `-vf "scale=1280:720,format=yuv420p" -r 24 -c:v libx264 -preset fast "${outputPath}"`,
    { stdio: "inherit" }
  );

  const key = `projects/${projectId}/final.mp4`;
  await r2.send(new PutObjectCommand({
    Bucket: process.env.R2_BUCKET_NAME,
    Key: key,
    Body: createReadStream(outputPath),
    ContentType: "video/mp4",
  }));

  const videoUrl = `${process.env.R2_PUBLIC_URL}/${key}`;
  await prisma.project.update({ where: { id: projectId }, data: { videoUrl, status: "rendered" } });
  return { videoUrl };
}, { connection, concurrency: 2 });

console.log("[RenderWorker] Ready.");
```

---

## 🔑 FILE 30 — `.env` (Secrets — Fill These In)

> On **Replit**, add these in the **🔒 Secrets** tab instead of a file.

```
DATABASE_URL=postgresql://user:password@host/ai_drama_studio
NEXTAUTH_SECRET=your-random-32-char-secret
NEXTAUTH_URL=https://your-replit-url.repl.co

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

OPENAI_API_KEY=
ELEVENLABS_API_KEY=
REPLICATE_API_TOKEN=

R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=ai-drama-studio
R2_PUBLIC_URL=https://your-bucket.r2.dev

REDIS_URL=redis://default:password@host:port
```

---

## ✅ Summary — What Each File Does

| # | File | What it does |
|---|---|---|
| 1 | `package.json` | Lists all libraries to install |
| 2-4 | Config files | Next.js, Tailwind, TypeScript settings |
| 5 | `prisma/schema.prisma` | Database tables |
| 6-8 | App shell | CSS, layout, auth wrapper |
| 9-17 | `src/lib/` | All AI & service connections |
| 18-24 | `src/app/api/` | Backend endpoints |
| 25-28 | `src/app/` | The 4 website pages |
| 29 | `workers/renderWorker.js` | Converts scenes → video |
| 30 | `.env` | Your secret API keys |
