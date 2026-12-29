# asemic
```ts
export const myFunc =
<T extends SomeLongGeneric>
(myArg: T) => {

}

export const myFunc2 =
<T extends SomeLongGeneric>
(myArg: T) =>
    someExpr
    
export class MyClass {
    constructor(
        public myState: number,
    ) {}
}

export class MyClass2 {
    myOpt1
    myOpt2
    myOpt3
    constructor(
        opts: {
            myOpt1: number,
            myOpt2: string,
            myOpt3: Whatever,
        }
    ) {
        this.myOpt1 = opts.myOpt1 ?? 0
        ...
    }
}
```
- no semicolon, seriously
  - few exception: `for`, `;[].forEach()` thingy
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
