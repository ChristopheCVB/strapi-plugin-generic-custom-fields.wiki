## Non Async Enum with labels

```typescript
// config/plugins.ts

import type { Config as GenericCustomFieldsConfig } from 'strapi-plugin-generic-custom-fields/dist/server/src/config'

const categories = [
  { value: 'fashion', label: 'Fashion' },
  { value: 'beauty', label: 'Beauty' },
  { value: 'electronics', label: 'Electronics' },
  { value: 'home', label: 'Home' },
  { value: 'sports', label: 'Sports' },
  { value: 'toys', label: 'Toys' },
  { value: 'books', label: 'Books' },
  { value: 'automotive', label: 'Automotive' },
]
export default () => ({
  'generic-custom-fields': {
    enabled: true,
    config: {
      customFields: [
        {
          name: 'Category',
          description: 'Select a category',
          icon: 'PuzzlePiece',
          fetchItems: () => ({ items: categories }),
          fetchItem: ({ value }) => categories.find((category) => category.value === value),
        },
      ]
    } satisfies GenericCustomFieldsConfig,
  }
})
```

## Async Fetch from an API

```typescript
// config/plugins.ts

import type { Config as GenericCustomFieldsConfig } from 'strapi-plugin-generic-custom-fields/dist/server/src/config'

export default () => ({
  'generic-custom-fields': {
    enabled: true,
    config: {
      customFields: [
        {
          name: 'StarWars Planet',
          description: 'A planet from StarWars',
          icon: 'Earth',
          fetchItems: async (_) => {
            const response = await fetch('https://swapi.info/api/planets')
            const data = await response.json() as { name: string, url: string }[]
            return {
              items: data.map((planet) => ({
                value: planet.url,
                label: planet.name,
              })),
            }
          },
          fetchItem: async ({ value }) => {
            const response = await fetch(value)
            const data = await response.json() as { name: string, url: string }
            return {
              value: data.url,
              label: data.name,
            }
          },
        },
      ],
    } satisfies GenericCustomFieldsConfig,
  },
})
```

## Async Fetch from an API with icons

```typescript
// config/plugins.ts

import type { Config as GenericCustomFieldsConfig } from 'strapi-plugin-generic-custom-fields/dist/server/src/config'
import type { IconifyInfo } from '@iconify/types'

interface IconifyAPIv2SearchResponse {
  // List of icons, including prefixes
  icons: string[]
  // Number of results. If same as `limit`, more results are available
  total: number
  // Number of results shown
  limit: number
  // Index of first result
  start: number
  // Info about icon sets
  collections: Record<string, IconifyInfo>
  // Copy of request, values are string
  request: Record<string, string>
}

export default () => ({
  'generic-custom-fields': {
    enabled: true,
    config: {
      customFields: [
        {
          name: 'Iconify Icon',
          description: 'An Iconify icon',
          icon: 'Image',
          searchable: true,
          fetchItems: async ({ query }) => {
            if (!query) {
              const response = await fetch('https://api.iconify.design/collections')
              if (!response.ok) {
                throw new Error(`Failed to fetch collections: ${response.status} ${response.statusText}`)
              }
              const data = await response.json() as Record<string, IconifyInfo>
              return {
                items: Object.entries(data).flatMap(([name, info]) => info.samples?.slice(0, 1).map((sample) => ({
                  value: `${name}:${sample}`,
                  label: `${name}:${sample}`,
                  icon: {
                    src: `https://api.iconify.design/${name}/${sample}.svg`,
                    colorMask: true,
                  },
                })) ?? []),
              }
            }

            const response = await fetch(`https://api.iconify.design/search?query=${query}`)
            if (!response.ok) {
              throw new Error(`Failed to fetch icons: ${response.status} ${response.statusText}`)
            }
            const data = await response.json() as IconifyAPIv2SearchResponse
            return {
              items: data.icons.map((icon) => ({
                value: icon,
                label: icon,
                icon: {
                  src: `https://api.iconify.design/${icon.split(':').join('/')}.svg`,
                  colorMask: true,
                },
              })),
            }
          },
          fetchItem: ({ value }) => {
            return {
              value: value,
              label: value,
              icon: {
                src: `https://api.iconify.design/${value.split(':').join('/')}.svg`,
                colorMask: true,
              },
            }
          },
        },
      ],
    } satisfies GenericCustomFieldsConfig,
  },
})
```

## Async Fetch from internal Strapi Documents

```typescript
// config/plugins.ts

import type { Config as GenericCustomFieldsConfig } from 'strapi-plugin-generic-custom-fields/dist/server/src/config'

export default () => ({
  'generic-custom-fields': {
    enabled: true,
    config: {
      customFields: [
        {
          name: 'Internal Document',
          description: 'An internal Document',
          icon: 'Paperclip',
          searchable: true,
          fetchItems: async ({ query }) => {
            const pages = await strapi.documents('api::page.page').findMany({
              ...(query && query.length > 0 ? {
                filters: {
                  title: {
                    $containsi: query,
                  },
                },
              } : {}),
            })
            const articles = await strapi.documents('api::article.article').findMany({
              ...(query && query.length > 0 ? {
                filters: {
                  title: {
                    $containsi: query,
                  },
                },
              } : {}),
            })
            const actions = await strapi.documents('api::action.action').findMany({
              ...(query && query.length > 0 ? {
                filters: {
                  title: {
                    $containsi: query,
                  },
                },
              } : {}),
            })
            const artists = await strapi.documents('api::artist.artist').findMany({
              ...(query && query.length > 0 ? {
                filters: {
                  $or: [
                    {
                      lastname: {
                        $containsi: query,
                      },
                    },
                    {
                      firstname: {
                        $containsi: query,
                      },
                    },
                  ],
                },
              } : {}),
              populate: {
                picture: true,
              },
            })
            const items = [
              {
                value: '/',
                label: '(/) Home',
                icon: {
                  src: 'https://api.iconify.design/mdi/home.svg',
                  colorMask: true,
                },
              },
              ...pages
                .map((page) => ({
                  value: `/${page.slug}`,
                  label: `(/${page.slug}) ${page.title}`,
                  icon: {
                    src: 'https://api.iconify.design/material-symbols/file-present.svg',
                    colorMask: true,
                  },
                }))
                .sort((a, b) => a.value.localeCompare(b.value)),
              ...articles
                .map((article) => ({
                  value: `/articles/${article.slug}`,
                  label: `(/articles/${article.slug}) ${article.title}`,
                  icon: {
                    src: 'https://api.iconify.design/material-symbols/newspaper.svg',
                    colorMask: true,
                  },
                }))
                .sort((a, b) => a.value.localeCompare(b.value)),
              ...actions
                .map((action) => ({
                  value: `/actions/${action.slug}`,
                  label: `(/actions/${action.slug}) ${action.title}`,
                  icon: {
                    src: `https://api.iconify.design/${action.icon.split(':')[0]}/${action.icon.split(':')[1]}.svg`,
                    colorMask: true,
                  },
                }))
                .sort((a, b) => a.value.localeCompare(b.value)),
              ...artists
                .map((artist) => ({
                  value: `/artistes/${artist.slug}`,
                  label: `(/artistes/${artist.slug}) ${artist.lastname} ${artist.firstname}`,
                  icon: {
                    src: artist.picture?.formats?.thumbnail?.url ?? 'https://api.iconify.design/material-symbols/person.svg',
                    colorMask: !artist.picture?.formats?.thumbnail?.url,
                  }
                }))
                .sort((a, b) => a.value.localeCompare(b.value)),
            ]
            return {
              items,
            }
          },
          fetchItem: async ({ value }) => {
            const documentType = value.split('/')[1]
            switch (documentType) {
            case 'articles': {
              const article = await strapi.documents('api::article.article').findFirst({
                filters: {
                  slug: value.replace(/^\/articles\//, ''),
                },
              })
              return {
                value: `/articles/${article.slug}`,
                label: `(/articles/${article.slug}) ${article.title}`,
                icon: {
                  src: 'https://api.iconify.design/material-symbols/newspaper.svg',
                  colorMask: true,
                },
              }
            }
            case 'actions': {
              const action = await strapi.documents('api::action.action').findFirst({
                filters: {
                  slug: value.replace(/^\/actions\//, ''),
                },
              })
              return {
                value: `/actions/${action.slug}`,
                label: `(/actions/${action.slug}) ${action.title}`,
                icon: {
                  src: `https://api.iconify.design/${action.icon.split(':')[0]}/${action.icon.split(':')[1]}.svg`,
                  colorMask: true,
                },
              }
            }
            case 'artistes': {
              const artist = await strapi.documents('api::artist.artist').findFirst({
                filters: {
                  slug: value.replace(/^\/artistes\//, ''),
                },
              })
              return {
                value: `/artistes/${artist.slug}`,
                label: `(/artistes/${artist.slug}) ${artist.lastname} ${artist.firstname}`,
                icon: {
                  src: artist.picture?.formats?.thumbnail?.url ?? 'https://api.iconify.design/material-symbols/person.svg',
                  colorMask: !artist.picture?.formats?.thumbnail?.url,
                },
              }
            }
            case '': {
              return {
                value: value,
                label: '(/) Home',
                icon: {
                  src: 'https://api.iconify.design/mdi/home.svg',
                  colorMask: true,
                },
              }
            }
            default: {
              const page = await strapi.documents('api::page.page').findFirst({
                filters: {
                  slug: value.replace(/^\//, ''),
                },
              })
              return {
                value: `/${page.slug}`,
                label: `(/${page.slug}) ${page.title}`,
                icon: {
                  src: 'https://api.iconify.design/material-symbols/file-present.svg',
                  colorMask: true,
                },
              }
            }
            }
          },
        },
      ],
    } satisfies GenericCustomFieldsConfig,
  },
})
```
