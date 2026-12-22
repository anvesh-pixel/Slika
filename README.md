<p align="center"><img src="docs/banner.svg" width="100%" alt="Slika: share photos, videos and GIFs"></p>

# Slika

A place to share photos, videos and GIFs. **[Open Slika](https://slika-ebon.vercel.app)**

## What you can do

- Browse a feed of everyone's pins, and filter it by photos, videos or GIFs
- Search for pins
- Upload a photo, video or GIF with a title and description
- Like, save and comment on pins
- Follow people and edit your own profile
- Switch between light and dark themes

You can browse without an account. Uploading and search need you to sign in.

The inbox is a design preview: it shows sample conversations and doesn't send messages yet.

## Built with

Next.js 15, React 19 and Tailwind CSS 4. Clerk handles sign-in, Supabase stores the uploads, and Prisma talks to a PostgreSQL database.

## Run it yourself

You need Node.js, a PostgreSQL database, a [Clerk](https://clerk.com) app and a [Supabase](https://supabase.com) project with a public storage bucket named `slika-uploads`.

1. Install the packages:

   ```bash
   npm install
   ```

2. Create a `.env` file with your own values:

   | Variable | What it is |
   | --- | --- |
   | `DATABASE_URL` | PostgreSQL connection string |
   | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
   | `CLERK_SECRET_KEY` | Clerk secret key |
   | `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |

3. Create the tables, then start the app at http://localhost:3000:

   ```bash
   npx prisma db push
   npm run dev
   ```

---

Made by [Anveshh](https://github.com/anvesh-pixel). See my other little helpers there.
