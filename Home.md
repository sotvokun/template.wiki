## FAQ
### **`honox/node-server`**: [vite] Internal server error: require is not defined
REFERENCE: https://github.com/honojs/honox/issues/43

add the "backend" packages in the `ssr.external` list.
```typescript
ssr: {
  external: ["drizzle-orm", "pg", "dotenv"],
},
```