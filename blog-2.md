


# 📄 blog-2.md

```md
# TypeScript Generics: Making Code Reusable and Safe

## Introduction

Generics TypeScript-এর একটি feature যা আমাদের একই code বিভিন্ন type এর জন্য ব্যবহার করতে দেয়, কিন্তু safety বজায় রেখে।

---

##  Problem Without Generics

```ts
function identity(value: any): any {
  return value;
}