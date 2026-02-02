# Notes

## Component Testing
- [@testing-library/jest-dom/vitest](https://github.com/testing-library/jest-dom) to match DOM. Ex: `.toHaveTextContent(/logout/i)`
- added react plugin that was causing 'ReferenceError: React is not defined' error on running test.
```js
//vitest.config.js
import react from '@vitejs/plugin-react-swc';

export default defineConfig({
    plugins: [react()],
//
```
