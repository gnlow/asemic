# asemic ts style guide
```ts
export const myFunc =
<T extends SomeLongGeneric>
(myArg: T) => {

}

export const myFunc2 =
<T extends SomeLongGeneric>
(myArg: T) =>
    someExpr*20+1
    
export class MyClass {
    constructor(
        public myState: number,
    ) {}
}

export interface MyClass2Options {
    myOpt1: number,
    myOpt2: string,
    myOpt3: Whatever,
}

export class MyClass2 {
    myOpt1
    myOpt2
    myOpt3
    constructor(
        opts: MyClass2Options,
    ) {
        this.myOpt1 = opts.myOpt1 ?? 0
        ...
    }
}
```
- no single-quot
- reduce space on arithmetic expr (`123*45+6`)
    - when it becoms too long, put space in a plausible way
    - ex: `x**2 + x*30/40`
- prefer `=>` over `function`
- put new line generic and arguments on `=>` as above example
- prefer `map`/`reduce` over `for`/`while` for daily writing
    - allow `for`/`while` for perfomance/some-specific-readability thingies
- it's ESM so you need to `export` thingies (if needed)
- no comments please
- omit types that can be infered
- use ESNew things when needed, such as `Map.getOrInsert` thingies
- class with 1-2 args? use parameter properties
- class with 3+ args? wrap it up into an object argument
    - but maybe try to keep args 1-2 please
    - maybe use `.fromBlahblah(...)` instead? up to you tho
- use trailing comma
- use 4 space indent
- no semicolon, seriously
  - few exception: `for`, `;[].forEach()` thingy
