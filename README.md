# VITE Knowledge Base

An internal knowledge base designed to help teams centralize information, document common questions, and make company knowledge easily accessible.

The platform allows anyone to browse and search for answers without signing in, while authorized team members can create, edit, and organize FAQs. Administrators have additional tools to manage users, permissions, and platform activity.

**[Live Demo](https://vite-knowledge-base-sigma.vercel.app/)** · **[GitHub Repository](https://github.com/LucasViniciusBermudes/VITE-Knowledge-Base)**

## Features

- **Knowledge Base:** Browse and search FAQs organized by categories and tags.
- **Rich Text Editor:** Create and edit articles with formatting, code blocks, lists, links, and images.
- **File Attachments:** Add images and attachments to knowledge base articles.
- **Category Management:** Create categories dynamically and customize their colors.
- **Favorites and Pinned Articles:** Save important content and highlight frequently accessed information.
- **View Tracking:** Track article views to identify the most consulted content.
- **Direct Links:** Share individual FAQ pages through dedicated URLs.
- **Data Import and Export:** Import and export the knowledge base in JSON format.
- **User Authentication:** Sign in using a username and password.
- **Role-Based Access:** Separate permissions between Admin and Member accounts.
- **User Management:** Administrators can create accounts, reset passwords, and manage user roles.
- **Activity Log:** Keep track of content creation, updates, and deletions.
- **Responsive Interface:** Support desktop and mobile devices with light and dark themes.

## Tech Stack

| Technology | Purpose |
|---|---|
| React 18 | User interface |
| Vite 5 | Development server and build tool |
| React Router DOM | Client-side routing |
| Supabase | Database, authentication, and file storage |
| Supabase Edge Functions | Administrative user management |
| Vercel | Deployment and hosting |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- A [Supabase](https://supabase.com/) project
- [Supabase CLI](https://supabase.com/docs/guides/cli)

### 1. Clone the repository

```bash
git clone https://github.com/LucasViniciusBermudes/VITE-Knowledge-Base.git

cd VITE-Knowledge-Base

npm install
```

### 2. Configure Supabase

Open the SQL Editor in your Supabase project and execute the SQL scripts in the following order:

1. `setup.sql` — Creates the FAQ database structure, security policies, storage configuration, and sample content.
2. `setup-users.sql` — Sets up user profiles and the Admin and Member roles.

### 3. Deploy the Edge Function

Authenticate with the Supabase CLI and link your local project:

```bash
npx supabase login

npx supabase link --project-ref YOUR_PROJECT_REF
```

Deploy the administrative user management function:

```bash
npx supabase functions deploy admin-users
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-publishable-key
VITE_LOGIN_EMAIL_DOMAIN=kb.yourdomain
```

Replace the values with your Supabase project credentials.

`VITE_LOGIN_EMAIL_DOMAIN` is a virtual email domain used to support username-based authentication. It does not need to be a registered domain.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL provided by Vite, usually:

```text
http://localhost:5173
```

### 6. Create the first administrator

In your Supabase dashboard:

1. Open **Authentication → Users**.
2. Create a user with the email `admin@kb.yourdomain`.
3. Enable **Auto Confirm User**.
4. Open the SQL Editor and execute:

```sql
UPDATE public.profiles
SET role = 'admin'
WHERE username = 'admin';
```

You can now sign in using the username `admin` and the password assigned during account creation.

Once logged in, the administrator can create and manage team accounts through the user management interface.

## Build and Deployment

Generate the production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

The optimized application is generated in the `dist/` directory.

To deploy with Vercel:

1. Import the GitHub repository into Vercel.
2. Configure the same environment variables used in your local `.env` file.
3. Deploy the application.

The repository includes a `vercel.json` configuration for application routing.

## Project Structure

```text
VITE-Knowledge-Base/
├── public/
├── src/
│   ├── components/
│   ├── context/
│   └── lib/
├── supabase/
│   └── functions/
│       └── admin-users/
├── setup.sql
├── setup-users.sql
├── vite.config.js
├── vercel.json
└── package.json
```

## License

This project is available as a public repository for learning and portfolio purposes.
