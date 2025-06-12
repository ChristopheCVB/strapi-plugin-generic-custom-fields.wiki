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
        { // Non Async Example (Enum with labels)
          name: 'Category',
          description: 'Select a category',
          icon: 'PuzzlePiece',
          inputSize: { default: 6, isResizable: true },
          fetchItems: ({ query }) => {
            return {
              items: [
                { value: 'fashion', label: 'Fashion' },
                { value: 'beauty', label: 'Beauty' },
                { value: 'electronics', label: 'Electronics' },
                { value: 'home', label: 'Home' },
                { value: 'sports', label: 'Sports' },
                { value: 'toys', label: 'Toys' },
                { value: 'books', label: 'Books' },
                { value: 'automotive', label: 'Automotive' },
              ]
            }
          },
          fetchItem: ({ value }) => ({ value, label: value }),
        },

        { // Async Example Fetch items from an API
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

        {  // Async Example with icons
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
                  iconSrc: `https://api.iconify.design/${name}/${sample}.svg`,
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
                iconSrc: `https://api.iconify.design/${icon.split(':').join('/')}.svg`,
              })),
            }
          },
          fetchItem: ({ value }) => {
            return {
              value: value,
              label: value,
              iconSrc: `https://api.iconify.design/${value.split(':').join('/')}.svg`,
            }
          },
        },
      ],
    } satisfies GenericCustomFieldsConfig,
  },
})

```