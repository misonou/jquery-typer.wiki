```typescript
interface TyperCommand {
    (tx: TyperTransaction, ...rest): any;
}
```