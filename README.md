# AACSearch Next.js

Next.js integration for AACSearch - Server-side search with React components.

## 🚀 Features

- **Full-Stack Integration**: Client and server-side search capabilities
- **App Router Support**: Built for Next.js 13+ App Router and Pages Router
- **SSR/SSG Ready**: Server-side rendering and static generation support
- **Edge Runtime**: Compatible with Edge Runtime and middleware
- **TypeScript First**: Complete TypeScript support with type inference
- **Performance Optimized**: Built-in caching and optimization strategies

## 📦 Installation

```bash
npm install @aacsearch/nextjs @aacsearch/react
# or
yarn add @aacsearch/nextjs @aacsearch/react
# or
pnpm add @aacsearch/nextjs @aacsearch/react
```

## 🛠 Quick Start

### App Router (Next.js 13+)

```tsx
// app/layout.tsx
import { AACSearchProvider } from '@aacsearch/nextjs';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <AACSearchProvider 
          apiKey={process.env.AACSEARCH_API_KEY!}
          organizationId={process.env.AACSEARCH_ORG_ID}
        >
          {children}
        </AACSearchProvider>
      </body>
    </html>
  );
}
```

```tsx
// app/search/page.tsx
import { SearchPage } from '@aacsearch/nextjs';

export default function Search() {
  return (
    <SearchPage
      title="Search"
      placeholder="What are you looking for?"
      showFilters={true}
    />
  );
}
```

### Pages Router (Next.js 12)

```tsx
// pages/_app.tsx
import { AACSearchProvider } from '@aacsearch/nextjs';
import type { AppProps } from 'next/app';

export default function App({ Component, pageProps }: AppProps) {
  return (
    <AACSearchProvider apiKey={process.env.NEXT_PUBLIC_AACSEARCH_API_KEY!}>
      <Component {...pageProps} />
    </AACSearchProvider>
  );
}
```

## 🧩 Components

### SearchPage

Complete search page with all features:

```tsx
import { SearchPage } from '@aacsearch/nextjs';

<SearchPage
  title="Search Our Content"
  subtitle="Find exactly what you're looking for"
  showFilters={true}
  showSorting={true}
  showStats={true}
  resultsPerPage={20}
  enableUrlState={true}
  customCSS={{
    searchBox: 'border-2 border-blue-500',
    results: 'grid grid-cols-1 md:grid-cols-2 gap-4'
  }}
/>
```

### ServerSearch

Server-side rendered search results:

```tsx
// app/search/[query]/page.tsx
import { ServerSearch } from '@aacsearch/nextjs';

interface Props {
  params: { query: string };
  searchParams: { [key: string]: string | string[] | undefined };
}

export default async function SearchResults({ params, searchParams }: Props) {
  return (
    <ServerSearch
      query={decodeURIComponent(params.query)}
      filters={searchParams}
      preloadResults={true}
    />
  );
}

// Enable ISR (Incremental Static Regeneration)
export const revalidate = 3600; // 1 hour
```

### SearchAPI

Built-in API route handler:

```tsx
// app/api/search/route.ts
import { createSearchHandler } from '@aacsearch/nextjs';

export const { GET, POST } = createSearchHandler({
  apiKey: process.env.AACSEARCH_API_KEY!,
  rateLimit: {
    requests: 100,
    window: '15m'
  },
  cache: {
    ttl: 300, // 5 minutes
    enabled: true
  }
});
```

## 🔧 Server-Side Features

### Server Actions (App Router)

```tsx
// app/actions.ts
import { searchAction } from '@aacsearch/nextjs/server';

export async function performSearch(query: string) {
  'use server';
  
  return await searchAction({
    query,
    organizationId: process.env.AACSEARCH_ORG_ID!,
    filters: { published: true }
  });
}
```

### getServerSideProps (Pages Router)

```tsx
// pages/search/[query].tsx
import { GetServerSideProps } from 'next';
import { getSearchResults } from '@aacsearch/nextjs/server';

interface Props {
  results: SearchResult[];
  query: string;
}

export default function SearchResults({ results, query }: Props) {
  return (
    <div>
      <h1>Results for "{query}"</h1>
      {results.map(result => (
        <div key={result.id}>{result.title}</div>
      ))}
    </div>
  );
}

export const getServerSideProps: GetServerSideProps = async ({ params }) => {
  const query = params?.query as string;
  
  const results = await getSearchResults({
    query,
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  return {
    props: { results, query }
  };
};
```

### Static Site Generation (SSG)

```tsx
// pages/docs/[...slug].tsx
import { GetStaticProps, GetStaticPaths } from 'next';
import { getSearchResults, getAllDocuments } from '@aacsearch/nextjs/server';

export const getStaticPaths: GetStaticPaths = async () => {
  const documents = await getAllDocuments({
    apiKey: process.env.AACSEARCH_API_KEY!,
    index: 'documentation'
  });

  const paths = documents.map(doc => ({
    params: { slug: doc.slug.split('/') }
  }));

  return { paths, fallback: 'blocking' };
};

export const getStaticProps: GetStaticProps = async ({ params }) => {
  const slug = (params?.slug as string[])?.join('/');
  
  const results = await getSearchResults({
    query: `slug:${slug}`,
    apiKey: process.env.AACSEARCH_API_KEY!
  });

  return {
    props: { document: results[0] || null },
    revalidate: 3600 // ISR: regenerate every hour
  };
};
```

## 🌍 Edge Runtime Support

```tsx
// app/api/search-edge/route.ts
import { createSearchHandler } from '@aacsearch/nextjs/edge';

export const runtime = 'edge';

export const { GET } = createSearchHandler({
  apiKey: process.env.AACSEARCH_API_KEY!,
  timeout: 5000
});
```

## 🔀 Middleware Integration

```tsx
// middleware.ts
import { withAACSearch } from '@aacsearch/nextjs/middleware';
import { NextResponse } from 'next/server';

export default withAACSearch({
  // Redirect /search to /search/all if no query
  matcher: '/search',
  handler: (req) => {
    if (!req.nextUrl.searchParams.get('q')) {
      return NextResponse.redirect(new URL('/search/all', req.url));
    }
  }
});
```

## 🎯 Advanced Configuration

### Custom Configuration

```tsx
// next.config.js
const { withAACSearch } = require('@aacsearch/nextjs/config');

module.exports = withAACSearch({
  aacsearch: {
    apiKey: process.env.AACSEARCH_API_KEY,
    organizationId: process.env.AACSEARCH_ORG_ID,
    indexes: {
      default: 'main-content',
      docs: 'documentation',
      blog: 'blog-posts'
    },
    caching: {
      enabled: true,
      ttl: 300,
      strategy: 'stale-while-revalidate'
    },
    analytics: {
      enabled: true,
      trackClicks: true,
      trackSearches: true
    }
  },
  // Your existing Next.js config
  images: {
    domains: ['example.com']
  }
});
```

### Environment Variables

```bash
# .env.local
AACSEARCH_API_KEY=your_api_key_here
AACSEARCH_ORG_ID=your_organization_id
AACSEARCH_BASE_URL=https://api.aacsearch.com
NEXT_PUBLIC_AACSEARCH_ANALYTICS=true
```

## 📊 Analytics & Monitoring

### Built-in Analytics

```tsx
import { AACSearchAnalytics } from '@aacsearch/nextjs';

export default function AnalyticsDashboard() {
  return (
    <AACSearchAnalytics
      timeRange="last-7-days"
      metrics={['searches', 'clicks', 'conversions']}
      showRealTime={true}
    />
  );
}
```

### Custom Event Tracking

```tsx
import { useAACSearchAnalytics } from '@aacsearch/nextjs';

function CustomSearch() {
  const { track } = useAACSearchAnalytics();

  const handleSearch = (query: string) => {
    track('search', {
      query,
      source: 'custom-component',
      timestamp: Date.now()
    });
  };

  return <SearchBox onSearch={handleSearch} />;
}
```

## 🚀 Performance Optimization

### Caching Strategies

```tsx
// app/api/search/route.ts
import { createSearchHandler } from '@aacsearch/nextjs';

export const { GET } = createSearchHandler({
  cache: {
    strategy: 'stale-while-revalidate',
    ttl: 300,
    tags: ['search-results'],
    vary: ['query', 'filters']
  }
});
```

### Preloading & Prefetching

```tsx
import { prefetchSearchResults } from '@aacsearch/nextjs';
import { useEffect } from 'react';

export default function HomePage() {
  useEffect(() => {
    // Prefetch popular searches
    prefetchSearchResults(['react', 'javascript', 'nextjs']);
  }, []);

  return <HomePage />;
}
```

## 🔗 Links

- [📚 Documentation](https://docs.aacsearch.com/nextjs)
- [🎮 Examples](https://github.com/AACSearch/nextjs/tree/main/examples)
- [🌐 AACSearch Platform](https://aacsearch.com)
- [🐛 Issues](https://github.com/AACSearch/nextjs/issues)

## 📄 License

MIT © [AACSearch](https://github.com/AACSearch)