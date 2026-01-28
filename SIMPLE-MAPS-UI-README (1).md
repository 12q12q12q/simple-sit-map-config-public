# Using @simple/maps-ui Component

A React component library for interactive GIS maps built with Leaflet and React Leaflet.

## Table of Contents

- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Configuration](#configuration)
- [Props Reference](#props-reference)
- [Examples](#examples)
- [Query Parameters](#query-parameters)
- [Next.js Integration](#nextjs-integration)

## Installation

Install the package as a dependency:

```bash
npm install @simple/maps-ui
# or
pnpm add @simple/maps-ui
# or
yarn add @simple/maps-ui
```

## Basic Usage

### Import the Component

```typescript
import { SimpleGisMap } from '@simple/maps-ui';
import { GisMapProps } from '@simple/maps-ui';
```

### Import Required Styles

Add the component's CSS to your application. In a Next.js `layout.tsx` or `_app.tsx`:

```typescript
import "@simple/maps-ui/dist/styles.css"
```

### Basic Example

```typescript
import { SimpleGisMap } from '@simple/maps-ui';
import { GisMapProps } from '@simple/maps-ui';

const mapConfig: GisMapProps = {
  name: 'My Map',
  center: { lat: 16, lng: -24 },
  zoom: 8,
  baseMaps: {
    arrayNew: [],
    rootBaseMaps: ['openstreetmap', 'googlesatellite']
  },
  groupLayers: [],
};

function MyMap() {
  return <SimpleGisMap config={mapConfig} />;
}
```

## Configuration

The `GisMapProps` interface defines the complete configuration for the map component.

### Minimal Configuration

```typescript
const minimalConfig: GisMapProps = {
  name: 'Simple Map',
  center: { lat: 16, lng: -24 },
  zoom: 8,
  showHeader: false,
  showLayers: false,
  showZoom: false,
  showLocation: false,
  showHome: false,
  showFullscreen: false,
  showWidgets: false,
  showScale: false,
  groupLayers: [],
  baseMaps: {
    arrayNew: [],
    rootBaseMaps: ['openstreetmap', 'googlesatellite']
  },
  widgets: [],
};
```

### Full Configuration with Layers and Widgets

```typescript
const fullConfig: GisMapProps = {
  name: 'Advanced GIS Map',
  center: { lat: 16, lng: -24 },
  zoom: 8,
  
  // Control Visibility
  showHeader: true,
  showLayers: true,
  panelLayers: true,
  panelWidgets: true,
  
  // Map Controls
  showZoom: true,
  showLocation: true,
  showHome: true,
  showFullscreen: true,
  showScale: true,
  
  // Layout Options
  footer: true,
  expand: true,
  locate: true,
  fullscreen: true,
  lock: true,
  
  // Base Maps Configuration
  baseMaps: {
    arrayNew: [
      { default: true, name: 'openstreetmap', active: true },
      { default: false, name: 'googlesatellite', active: true },
      { default: false, name: 'googlemaps', active: true }
    ],
    rootBaseMaps: ['openstreetmap', 'googlesatellite']
  },
  
  // Layer Groups
  groupLayers: [
    {
      title: 'My Layer Group',
      visible: true,
      layers: [
        {
          id: 250,
          code: 'Line_DV',
          name: 'Line Layer',
          type: 'WFS',
          geomType: 'LineString',
          url: '/geoserver/gismap/ows',
          options: {
            typeName: 'Line_DV',
            maxFeatures: 10
          },
          editable: true,
          visible: true
        },
        {
          id: 249,
          code: 'Polygon_DT',
          name: 'Polygon Layer',
          type: 'WFS',
          geomType: 'Polygon',
          url: '/geoserver/gismap/ows',
          options: {
            typeName: 'Polygon_DT',
            maxFeatures: 50
          },
          editable: true,
          visible: true
        },
        {
          id: 389,
          code: 'DEMO_TEST_WMS',
          name: 'WMS Layer',
          type: 'WMS',
          geomType: 'Polygon',
          url: 'http://example.com/geoserver/gismap/wms',
          options: {
            typeName: 'gismap:Point_DT',
            bbox: [
              [14.9043, -23.5195],
              [14.9425, -23.4807]
            ]
          },
          editable: false,
          visible: true
        }
      ]
    }
  ],
  
  // Widgets
  widgets: [
    {
      active: true,
      type: 'edition',
      title: 'Edition',
      nome: 'edition',
      icon: 'fa-pencil',
      position: '',
      control: {
        button: true
      },
      data: {
        infos: [
          {
            layer: 250,
            attributes: [
              {
                name: 'terreno',
                description: 'Terrain type',
                defaultValue: ''
              }
            ]
          }
        ]
      }
    }
  ]
};
```

## Props Reference

### SimpleGisMap Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `config` | `GisMapProps` | Yes | Complete map configuration object |
| `onCoordinatesChange` | `(result: unknown) => void` | No | Callback fired when map is clicked |

### GisMapProps Interface

```typescript
interface GisMapProps {
  // Basic Information
  name: string;
  center: { lat: number; lng: number };
  zoom: number;
  
  // Visibility Controls
  showHeader?: boolean;
  showLayers?: boolean;
  showZoom?: boolean;
  showLocation?: boolean;
  showHome?: boolean;
  showFullscreen?: boolean;
  showWidgets?: boolean;
  showScale?: boolean;
  
  // Layout Options
  panelLayers?: boolean;
  panelWidgets?: boolean;
  footer?: boolean;
  expand?: boolean;
  locate?: boolean;
  fullscreen?: boolean;
  lock?: boolean;
  
  // Base Maps
  baseMaps: {
    arrayNew: Array<{
      default: boolean;
      name: string;
      active: boolean;
    }>;
    rootBaseMaps: readonly string[];
  };
  
  // Layers
  groupLayers: Array<{
    title: string;
    visible: boolean;
    layers: Layer[];
  }>;
  
  // Widgets
  widgets?: Array<Widget>;
}
```

### Supported Base Maps

The following base maps are available:

- `openstreetmap`
- `googlesatellite`
- `googlemaps`
- `esrisatellite`
- `esriworldtopo`
- `esriterrain`
- `cartodb`
- `opentopomap`

### Layer Types

#### WFS (Web Feature Service) Layer

```typescript
{
  id: number;
  code: string;
  name: string;
  type: 'WFS';
  geomType: 'Point' | 'LineString' | 'Polygon';
  url: string;
  options: {
    typeName: string;
    maxFeatures: number;
  };
  editable: boolean;
  visible: boolean;
}
```

#### WMS (Web Map Service) Layer

```typescript
{
  id: number;
  code: string;
  name: string;
  type: 'WMS';
  geomType: 'Point' | 'LineString' | 'Polygon';
  url: string;
  options: {
    typeName: string;
    bbox: [[number, number], [number, number]];
  };
  editable: boolean;
  visible: boolean;
}
```

## Examples

### Example 1: Simple Map with Coordinates Listener

```typescript
'use client';

import { useEffect, useState } from 'react';
import dynamic from 'next/dynamic';
import { SimpleGisMap } from '@simple/maps-ui';
import { GisMapProps } from '@simple/maps-ui';

const SimpleGisMap = dynamic(
  () => import('@simple/maps-ui').then((mod) => mod.SimpleGisMap),
  { ssr: false }
);

interface Coordinates {
  lat: number;
  lng: number;
  zoom: number;
}

export const MapGetCoordinants = ({
  onCoordinatesChange,
  initialLat = 16,
  initialLng = -24,
  initialZoom = 8,
}: {
  onCoordinatesChange?: (coords: Coordinates) => void;
  initialLat?: number;
  initialLng?: number;
  initialZoom?: number;
}) => {
  const handleMapClick = (result: unknown) => {
    if (!result) return;
    /* eslint-disable @typescript-eslint/ban-ts-comment */
    // @ts-ignore
    const { coords, zoom } = result;
    if (onCoordinatesChange) {
      onCoordinatesChange({ ...coords, zoom });
    }
  };

  const data: GisMapProps = {
    name: 'Get Coordinates',
    center: { lat: initialLat, lng: initialLng },
    zoom: initialZoom,
    showHeader: false,
    showLayers: false,
    showZoom: false,
    showLocation: false,
    showHome: false,
    showFullscreen: false,
    showWidgets: false,
    showScale: false,
    groupLayers: [],
    baseMaps: {
      arrayNew: [],
      rootBaseMaps: ['openstreetmap', 'googlesatellite']
    },
    widgets: [],
  };

  return (
    <div className="w-full relative border rounded-lg overflow-hidden" style={{ height: '400px' }}>
      <SimpleGisMap config={data} onCoordinatesChange={handleMapClick} />
    </div>
  );
};
```

### Example 2: Dynamic Map Loading from API

```typescript
'use client';

import { useEffect, useState } from 'react';
import dynamic from 'next/dynamic';
import { SimpleGisMap, GisMapProps } from '@simple/maps-ui';

const SimpleGisMap = dynamic(
  () => import('@simple/maps-ui').then((mod) => mod.SimpleGisMap),
  { ssr: false }
);

function MapComponent({ code }: { code: string }) {
  const [currentMap, setCurrentMap] = useState<GisMapProps | null>(null);

  useEffect(() => {
    // Fetch map configuration from your API
    fetch(`/api/map/integration?code=${code}`)
      .then(res => res.json())
      .then(map => setCurrentMap(map));
  }, [code]);

  if (!currentMap) return <div>Loading map...</div>;

  return (
    <div style={{ height: '100vh', width: '100%' }}>
      <SimpleGisMap config={currentMap} />
    </div>
  );
}

export { MapComponent };
```

### Example 3: Controlling Map Through State

Since `@simple/maps-ui` doesn't support refs directly, you can control the map by updating the config state:

```typescript
'use client';

import { useEffect, useState } from 'react';
import dynamic from 'next/dynamic';
import { SimpleGisMap, GisMapProps } from '@simple/maps-ui';

const SimpleGisMap = dynamic(
  () => import('@simple/maps-ui').then((mod) => mod.SimpleGisMap),
  { ssr: false }
);

function MapComponent({ code }: { code: string }) {
  const [currentMap, setCurrentMap] = useState<GisMapProps | null>(null);
  const [zoom, setZoom] = useState(8);

  useEffect(() => {
    // Fetch map configuration from your API
    //https://api-dev-simplegt.nosi.cv
    const fetchMap = async () => {
      const response = await fetch(`/api/map/integration?code=${code}`);
      const map = await response.json();
      setCurrentMap(map);
    };
    fetchMap();
  }, [code]);

  // Update map configuration to zoom in
  const handleZoomIn = () => {
    setZoom(prev => Math.min(prev + 1, 18));
    if (currentMap) {
      setCurrentMap({ ...currentMap, zoom: Math.min(zoom + 1, 18) });
    }
  };

  // Update map configuration to center on location
  const handleGoToLocation = (lat: number, lng: number) => {
    if (currentMap) {
      setCurrentMap({ 
        ...currentMap, 
        center: { lat, lng },
        zoom: 15
      });
    }
  };

  return currentMap ? (
    <>
      <div style={{ marginBottom: '10px' }}>
        <button onClick={handleZoomIn}>Zoom In</button>
        <button onClick={() => handleGoToLocation(16, -24)}>
          Go to Location
        </button>
      </div>
      <div style={{ height: '100vh', width: '100%' }}>
        <SimpleGisMap config={currentMap} />
      </div>
    </>
  ) : (
    <div>Loading map...</div>
  );
}

export { MapComponent };
```

**Note:** Refs are not supported by the `SimpleGisMap` component. Instead, control the map by updating the config prop with new values (center, zoom, layers, etc.).

### Example 4: Using Exported Constants

The package also exports constants that can be useful:

```typescript
import { GIS_BASEMAPS, GIS_WIDGETS_OPTIONS } from '@simple/maps-ui';

// Get available base maps
const basemaps = GIS_BASEMAPS.map(basemap => ({
  label: basemap.name,
  value: basemap.id,
}));

// Get available widgets
const widgets = GIS_WIDGETS_OPTIONS;
```

## Controlling the Map Programmatically

Since refs are not directly supported, you control the map by updating the `config` prop:

### Update Map Center and Zoom

```typescript
const handleNavigateToLocation = (lat: number, lng: number) => {
  setCurrentMap(prev => prev ? {
    ...prev,
    center: { lat, lng },
    zoom: 15
  } : null);
};
```

### Show/Hide Layers

```typescript
const toggleLayerVisibility = (layerId: number) => {
  setCurrentMap(prev => {
    if (!prev) return prev;
    
    return {
      ...prev,
      groupLayers: prev.groupLayers.map(group => ({
        ...group,
        layers: group.layers.map(layer => 
          layer.id === layerId 
            ? { ...layer, visible: !layer.visible }
            : layer
        )
      }))
    };
  });
};
```

### Change Base Map

```typescript
const changeBaseMap = (baseMapName: string) => {
  setCurrentMap(prev => prev ? {
    ...prev,
    baseMaps: {
      ...prev.baseMaps,
      arrayNew: prev.baseMaps.arrayNew.map(bm => ({
        ...bm,
        default: bm.name === baseMapName
      }))
    }
  } : null);
};
```

## Query Parameters

You can use URL query parameters to automatically select and highlight specific features on the map when it loads. This is particularly useful for deep linking to specific map features or filtering data.

### Basic Usage

Add query parameters to your map URL to filter and select features:

```
http://localhost:3003/maps/teste?query_expression=layerid:001999b2d-5b08-7378-940c-35fc8ffcb8b1&nip:1911
```

### Query Parameters

#### `query_expression`

Use `query_expression` to filter by layer ID. The format is `layerid:UUID`:

```
?query_expression=layerid:001999b2d-5b08-7378-940c-35fc8ffcb8b1
```

This will:
- Select the layer with the specified ID
- Highlight the feature on the map
- Zoom to the feature's extent (if applicable)

#### Additional Attribute Filters

You can add additional query parameters to filter by layer attributes. For example:

```
?query_expression=layerid:001999b2d-5b08-7378-940c-35fc8ffcb8b1&nip:1911
```

This will:
- Select the layer by ID
- Filter features by the `nip` attribute with value `1911`
- Display only matching features

### Example: Reading Query Parameters in Next.js

Here's how to read and use query parameters in a Next.js page:

```typescript
'use client';

import { useEffect, useState } from 'react';
import { useSearchParams } from 'next/navigation';
import dynamic from 'next/dynamic';
import { SimpleGisMap, GisMapProps } from '@simple/maps-ui';

const SimpleGisMap = dynamic(
  () => import('@simple/maps-ui').then((mod) => mod.SimpleGisMap),
  { ssr: false }
);

export default function MapPage() {
  const searchParams = useSearchParams();
  const [currentMap, setCurrentMap] = useState<GisMapProps | null>(null);

  useEffect(() => {
    // Get query parameters
    const queryExpression = searchParams.get('query_expression');
    const nip = searchParams.get('nip');
    
    // Parse layer ID from query_expression
    let layerId: string | null = null;
    if (queryExpression?.startsWith('layerid:')) {
      layerId = queryExpression.replace('layerid:', '');
    }

    // Fetch map configuration
    const fetchMap = async () => {
      const response = await fetch(`/api/map/integration?code=teste`);
      const map = await response.json();
      
      // Apply filters if query parameters are present
      if (layerId) {
        // The map component will automatically handle the query_expression
        // You may need to adjust your API or map configuration to support this
        setCurrentMap(map);
      } else {
        setCurrentMap(map);
      }
    };
    
    fetchMap();
  }, [searchParams]);

  if (!currentMap) return <div>Loading map...</div>;

  return (
    <div style={{ height: '100vh', width: '100%' }}>
      <SimpleGisMap config={currentMap} />
    </div>
  );
}
```

### Example: Server-Side Query Parameter Handling

If you're using a server component or API route, you can handle query parameters like this:

```typescript
// app/maps/[code]/page.tsx
import { SimpleGisMap, GisMapProps } from '@simple/maps-ui';

export default async function MapPage({
  params,
  searchParams,
}: {
  params: { code: string };
  searchParams: { query_expression?: string; nip?: string };
}) {
  // Access query parameters
  const queryExpression = searchParams.query_expression;
  const nip = searchParams.nip;

  // Fetch map configuration
  const mapResponse = await fetch(`${process.env.API_URL}/api/map/integration?code=${params.code}`);
  const map: GisMapProps = await mapResponse.json();

  // The map component will automatically process query parameters
  // when the URL contains query_expression and other filters

  return (
    <div style={{ height: '100vh', width: '100%' }}>
      <SimpleGisMap config={map} />
    </div>
  );
}
```

### Supported Query Parameter Formats

- `query_expression=layerid:UUID` - Select a specific layer by its UUID
- `attribute:value` - Filter features by any layer attribute (e.g., `nip:1911`, `name:example`)
- Multiple parameters can be combined: `?query_expression=layerid:xxx&nip:1911&status:active`

**Note:** The map component automatically reads query parameters from the URL and applies them when the map initializes. Make sure your map configuration and layers support the query parameters you're using.

## Next.js Integration

### Dynamic Import (Recommended)

Since the map component uses Leaflet and client-side features, always use dynamic imports with SSR disabled:

```typescript
import dynamic from 'next/dynamic';

const SimpleGisMap = dynamic(
  () => import('@simple/maps-ui').then((mod) => mod.SimpleGisMap),
  { ssr: false }
);
```

### Add Styles to Layout

In your root layout or `_app.tsx`:

```typescript
import "@simple/maps-ui/dist/styles.css"
```

### Client Component

Mark the component that uses the map as a client component:

```typescript
'use client';

// ... your component code
```


