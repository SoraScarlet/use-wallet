---
layout:
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
---

# Runtime Node Configuration

Starting with v4.0.0, use-wallet provides methods to update Algod node configurations at runtime. This feature gives users the freedom to connect to their preferred nodes while maintaining your application's default configuration as a fallback option.

Common use cases include:

* Users running their own private Algod nodes
* Teams working with custom network configurations
* Connecting to a backup node when the primary node is unavailable

### Choosing a backup node

Choose an **Algod API** endpoint for the network you're configuring. For example, [Nodely's backup endpoints](https://nodely.io/docs/free/backup/) include two similar TestNet hosts. Use `testnet-api.algonode.xyz` for Algod. The `testnet-idx.algonode.xyz` host serves the Indexer.

For other hosted nodes, compare networks, available APIs and usage limits in the [Chain.Love](https://algorand.chain.love/toolbox/apis) Algorand directory. Get the Algod base URL and authentication requirements from the provider.

### Basic Usage

The `useNetwork` hook/composable provides two methods for managing node configurations:

* `updateAlgodConfig` - Update a network's node configuration
* `resetNetworkConfig` - Reset a network's configuration to defaults

The examples below update TestNet. If another network is active, the client keeps using it until you [switch to TestNet](switching-networks.md). `updateAlgodConfig` keeps any fields you omit, so these examples explicitly clear the previous node's token and custom headers when switching to a public endpoint.

{% tabs %}
{% tab title="React" %}
```tsx
import { useNetwork } from '@txnlab/use-wallet-react'

function NodeConfig() {
  const { updateAlgodConfig, resetNetworkConfig } = useNetwork()

  const handleNodeChange = () => {
    // Update node configuration for TestNet
    updateAlgodConfig('testnet', {
      baseServer: 'https://testnet-api.algonode.xyz',
      port: '443',
      token: '',
      headers: {}
    })
  }

  const handleReset = () => {
    // Reset TestNet back to default configuration
    resetNetworkConfig('testnet')
  }

  return (
    <div>
      <button onClick={handleNodeChange}>
        Use TestNet Backup
      </button>
      <button onClick={handleReset}>
        Reset TestNet
      </button>
    </div>
  )
}
```
{% endtab %}

{% tab title="Vue" %}
```typescript
<script setup lang="ts">
  import { useNetwork } from '@txnlab/use-wallet-vue'

  const { updateAlgodConfig, resetNetworkConfig } = useNetwork()

  const handleNodeChange = () => {
    // Update node configuration for TestNet
    updateAlgodConfig('testnet', {
      baseServer: 'https://testnet-api.algonode.xyz',
      port: '443',
      token: '',
      headers: {}
    })
  }

  const handleReset = () => {
    // Reset TestNet back to default configuration
    resetNetworkConfig('testnet')
  }
</script>

<template>
  <div>
    <button @click="handleNodeChange">
      Use TestNet Backup
    </button>
    <button @click="handleReset">
      Reset TestNet
    </button>
  </div>
</template>
```
{% endtab %}

{% tab title="Solid" %}
```tsx
import { useNetwork } from '@txnlab/use-wallet-solid'

function NodeConfig() {
  const { updateAlgodConfig, resetNetworkConfig } = useNetwork()

  const handleNodeChange = () => {
    // Update node configuration for TestNet
    updateAlgodConfig('testnet', {
      baseServer: 'https://testnet-api.algonode.xyz',
      port: '443',
      token: '',
      headers: {}
    })
  }

  const handleReset = () => {
    // Reset TestNet back to default configuration
    resetNetworkConfig('testnet')
  }

  return (
    <div>
      <button onClick={handleNodeChange}>
        Use TestNet Backup
      </button>
      <button onClick={handleReset}>
        Reset TestNet
      </button>
    </div>
  )
}
```
{% endtab %}

{% tab title="Svelte" %}
```typescript
<script lang="ts">
  import { useNetwork } from '@txnlab/use-wallet-svelte'

  const { updateAlgodConfig, resetNetworkConfig } = useNetwork()

  const handleNodeChange = () => {
    // Update node configuration for TestNet
    updateAlgodConfig('testnet', {
      baseServer: 'https://testnet-api.algonode.xyz',
      port: '443',
      token: '',
      headers: {}
    })
  }

  const handleReset = () => {
    // Reset TestNet back to default configuration
    resetNetworkConfig('testnet')
  }
</script>

<div>
  <button onclick={handleNodeChange}>
    Use TestNet Backup
  </button>
  <button onclick={handleReset}>
    Reset TestNet
  </button>
</div>
```
{% endtab %}
{% endtabs %}

### Configuration Persistence

Node configurations are automatically saved to local storage. This means:

* Custom configurations persist across page reloads
* Each network's configuration can be customized independently
* Resetting a network restores the settings your app supplied for that network, or the built-in defaults if you used them

The browser stores custom tokens and headers along with the server URL. Keep private API keys out of client-side node configurations.

### Configuration Options

The second argument to `updateAlgodConfig` is a `Partial<AlgodConfig>`. You can import `AlgodConfig` from `@txnlab/use-wallet`. Its fields are shown below.

```typescript
import type algosdk from 'algosdk'

interface AlgodConfig {
  // API token, authentication header or custom HTTP client
  token: string | algosdk.AlgodTokenHeader | algosdk.CustomTokenHeader | algosdk.BaseHTTPClient

  // Base URL of the node
  baseServer: string

  // Port number (optional)
  port?: string | number

  // Custom headers (optional)
  headers?: Record<string, string>
}
```

### Automatic Updates

When updating the configuration for the active network, use-wallet automatically:

1. Creates a new Algod client with the updated configuration
2. Updates all components that depend on the Algod client
3. Saves the configuration to local storage

No additional steps are needed to start using the new node.

### Example Form

The form below replaces the active network's server, port and token, and clears the previous node's custom headers. Keep an empty port as `''` so the SDK uses the URL's default port. If you save `undefined` instead, the field disappears from local storage and an app-supplied port can return on reload.

This example assumes the user stays on the same network while editing. Reset restores the client settings. If you also want to update the input fields, repopulate them from the restored configuration.

{% tabs %}
{% tab title="React" %}
```tsx
import { useState } from 'react'
import { useNetwork } from '@txnlab/use-wallet-react'

function NodeConfigForm() {
  const {
    activeNetwork,
    activeNetworkConfig,
    updateAlgodConfig,
    resetNetworkConfig
  } = useNetwork()
  
  const [formData, setFormData] = useState({
    baseServer: activeNetworkConfig.algod.baseServer,
    port: activeNetworkConfig.algod.port || '',
    token: ''
  })
  const [error, setError] = useState('')

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault()
    setError('')

    try {
      updateAlgodConfig(activeNetwork, {
        baseServer: formData.baseServer,
        port: formData.port,
        token: formData.token || '',
        headers: {}
      })
    } catch (error: any) {
      setError(error.message)
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <h3>Configure {activeNetwork} Node</h3>
      
      <div>
        <label>Server URL:</label>
        <input
          type="url"
          value={formData.baseServer}
          onChange={(e) => setFormData((d) => ({ ...d, baseServer: e.target.value }))}
          required
        />
      </div>

      <div>
        <label>Port:</label>
        <input
          type="text"
          value={formData.port}
          onChange={(e) => setFormData((d) => ({ ...d, port: e.target.value }))}
          placeholder="Optional"
        />
      </div>

      <div>
        <label>Token:</label>
        <input
          type="password"
          value={formData.token}
          onChange={(e) => setFormData((d) => ({ ...d, token: e.target.value }))}
          placeholder="Optional"
        />
      </div>

      {error && (
        <div className="error">
          {error}
        </div>
      )}

      <div>
        <button type="submit">
          Update Node
        </button>
        <button type="button" onClick={() => resetNetworkConfig(activeNetwork)}>
          Reset to Default
        </button>
      </div>
    </form>
  )
}
```
{% endtab %}

{% tab title="Vue" %}
```typescript
<script setup lang="ts">
  import { ref } from 'vue'
  import { useNetwork } from '@txnlab/use-wallet-vue'

  const {
    activeNetwork,
    activeNetworkConfig,
    updateAlgodConfig,
    resetNetworkConfig
  } = useNetwork()

  const formData = ref({
    baseServer: activeNetworkConfig.value.algod.baseServer,
    port: activeNetworkConfig.value.algod.port || '',
    token: ''
  })

  const error = ref('')

  const handleSubmit = (e: Event) => {
    e.preventDefault()
    error.value = ''

    try {
      updateAlgodConfig(activeNetwork.value, {
        baseServer: formData.value.baseServer,
        port: formData.value.port,
        token: formData.value.token || '',
        headers: {}
      })
    } catch (err: any) {
      error.value = err.message
    }
  }
</script>

<template>
  <form @submit="handleSubmit">
    <h3>Configure {{ activeNetwork }} Node</h3>
    
    <div>
      <label>Server URL:</label>
      <input
        type="url"
        v-model="formData.baseServer"
        required
      />
    </div>

    <div>
      <label>Port:</label>
      <input
        type="text"
        v-model="formData.port"
        placeholder="Optional"
      />
    </div>

    <div>
      <label>Token:</label>
      <input
        type="password"
        v-model="formData.token"
        placeholder="Optional"
      />
    </div>

    <div v-if="error" class="error">
      {{ error }}
    </div>

    <div>
      <button type="submit">
        Update Node
      </button>
      <button type="button" @click="() => resetNetworkConfig(activeNetwork)">
        Reset to Default
      </button>
    </div>
  </form>
</template>
```
{% endtab %}

{% tab title="Solid" %}
```tsx
import { createSignal } from 'solid-js'
import { useNetwork } from '@txnlab/use-wallet-solid'

function NodeConfigForm() {
  const {
    activeNetwork,
    activeNetworkConfig,
    updateAlgodConfig,
    resetNetworkConfig
  } = useNetwork()
  
  const [formData, setFormData] = createSignal({
    baseServer: activeNetworkConfig().algod.baseServer,
    port: activeNetworkConfig().algod.port || '',
    token: ''
  })
  
  const [error, setError] = createSignal('')

  const handleSubmit = (e: Event) => {
    e.preventDefault()
    setError('')

    try {
      updateAlgodConfig(activeNetwork(), {
        baseServer: formData().baseServer,
        port: formData().port,
        token: formData().token || '',
        headers: {}
      })
    } catch (err: any) {
      setError(err.message)
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <h3>Configure {activeNetwork()} Node</h3>
      
      <div>
        <label>Server URL:</label>
        <input
          type="url"
          value={formData().baseServer}
          onChange={(e) => setFormData((d) => ({ ...d, baseServer: e.currentTarget.value }))}
          required
        />
      </div>

      <div>
        <label>Port:</label>
        <input
          type="text"
          value={formData().port}
          onChange={(e) => setFormData((d) => ({ ...d, port: e.currentTarget.value }))}
          placeholder="Optional"
        />
      </div>

      <div>
        <label>Token:</label>
        <input
          type="password"
          value={formData().token}
          onChange={(e) => setFormData((d) => ({ ...d, token: e.currentTarget.value }))}
          placeholder="Optional"
        />
      </div>

      {error() && (
        <div class="error">
          {error()}
        </div>
      )}

      <div>
        <button type="submit">
          Update Node
        </button>
        <button type="button" onClick={() => resetNetworkConfig(activeNetwork())}>
          Reset to Default
        </button>
      </div>
    </form>
  )
}
```
{% endtab %}

{% tab title="Svelte" %}
```typescript
<script lang="ts">
  import { useNetwork } from '@txnlab/use-wallet-svelte'

  const {
    activeNetwork,
    activeNetworkConfig,
    updateAlgodConfig,
    resetNetworkConfig
  } = useNetwork()

  const formData = $state({
    baseServer: activeNetworkConfig.current.algod.baseServer,
    port: activeNetworkConfig.current.algod.port || '',
    token: ''
  })

  let error = $state('')

  const handleSubmit = (e: Event) => {
    e.preventDefault()
    error = ''

    try {
      updateAlgodConfig(activeNetwork.current, {
        baseServer: formData.baseServer,
        port: formData.port,
        token: formData.token || '',
        headers: {}
      })
    } catch (err: any) {
      error = err.message
    }
  }
</script>

<form onsubmit={handleSubmit}>
  <h3>Configure {activeNetwork.current} Node</h3>
  
  <div>
    <label for="algod-server">Server URL:</label>
    <input
      id="algod-server"
      type="url"
      bind:value={formData.baseServer}
      required
    />
  </div>

  <div>
    <label for="algod-port">Port:</label>
    <input
      id="algod-port"
      type="text"
      bind:value={formData.port}
      placeholder="Optional"
    />
  </div>

  <div>
    <label for="algod-token">Token:</label>
    <input
      id="algod-token"
      type="password"
      bind:value={formData.token}
      placeholder="Optional"
    />
  </div>

  {#if error}
    <div class="error">
      {error}
    </div>
  {/if}

  <div>
    <button type="submit">
      Update Node
    </button>
    <button type="button" onclick={() => resetNetworkConfig(activeNetwork.current)}>
      Reset to Default
    </button>
  </div>
</form>
```
{% endtab %}
{% endtabs %}

