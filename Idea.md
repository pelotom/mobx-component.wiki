Switch from modifying components to modifying element creation:

```ts
import * as React from 'react'
import { observer } from 'mobx-react'

const cache = new Map<React.StatelessComponent<any>, React.ComponentClass<any>>()

export default function<M>(component: React.StatelessComponent<M>, model: M, children?: React.ReactNode[]) {
  let observed = cache.get(component)

  if (!observed) {
    observed = observer<{ model: M }>(({ model }) => component(model))
    cache.set(component, observed)
  }

  return React.createElement(observed, { model }, children)
}
```