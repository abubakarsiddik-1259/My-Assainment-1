# TypeScript: Why `any` is Dangerous and Why `unknown` is Better

## Introduction

TypeScript ব্যবহার করার মূল কারণ হলো type safety রাখা। কিন্তু অনেক সময় আমরা `any` ব্যবহার করি, যা পুরো safety system নষ্ট করে দেয়। তাই `unknown` বেশি safe বলা হয়।








##  Problem with `any`

`any` ব্যবহার করলে TypeScript আর কোনো check করে না।

```ts
let data: any;

data = "Hello";

data.toUpperCase()

data = 10;
data.toUpperCase()