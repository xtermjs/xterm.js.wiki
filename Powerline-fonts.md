Helper to print powerline characters in the current font:

```ts
for (let i = 0xA0; i <= 0xD6; i++) {
  term.write(String.fromCharCode(0xE000 + i) + ' ');
}
```