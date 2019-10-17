# Install TypeScript

```
cmd> npm install -g typescript
```

# TSC

* 就是TypeScript Compiler
* 它會將.ts, .tsx 轉譯成browser能執行的 .js
* ``` cmd> tsc -v ``` 指令可以看TypeScript version

  > 如果印出來的版本是1.X的話，請去環境變數把Typescript的路徑複製到檔案總管，看你本機有什麼版本，請改成至少2.X以上，然後重開cmd再試一次
* ``` cmd> tsc --init``` 指令會產生tsconfig.json
* ``` cmd> tsc ``` 指令會build ts file

  > ``` cmd> tsc filename``` 可以build指定的ts file
* 如果使用VSCode的話，用 ```Ctrl + Shift + B``` 就可以build ts

  > 如果你前面有碰到環境變數那個雷的話，記得重開Terminal

# tsconfig.json

* tsc會根據tsconfig.json build ts
* VSCode也會吃這份檔案，所以在開發時期就會以紅色底線標示TS Error
* vue cli create出來的TS Vue project會直接產生一份tsconfig.json

  > 我個人通常都會再加以下三個設定，避免TS太嚴謹非常惱人
  > ```json
  > "noImplicitAny": false,
  > "strictNullChecks": false,
  > "strictPropertyInitialization": false,
  > ```
* 如果在tsconfig.json中加上
  ```json
  "sourceMap": true,
  ```

  build ts的時候，除了產生對應的.js檔外，會出現對應名稱的.js.map檔
  所以就會變成像這樣:

  > Person.ts
  >
  > Person.js
  > 
  > Person.js.map

  .map檔的用意就在於讓browser可以透過它來mapping js跟ts對應的行數

  所以就可以在browser debug ts檔了!

  > 注意！如果你不想讓user看到你原本TS的code的話，請不要deploy那些.map檔

# 如何讓Visual Studio build TS

其實只要在你的TS folder下一樣加上tsconfig.json即可
```json
{
    "compilerOptions": {
        // Your config
    },
    "compileOnSave": true
}
```
值得注意的是 ```compileOnSave``` 這個設定

當你設定好tsconfig.json之後，重開Visual Studio

在你編輯完TS檔然後存檔時，它會自動幫你build TS (在最下面的狀態列可以看到)

# 基本語法

```ts
const anyThing: type = something;

class AAA {
    propertyName: type = defaultValue;

    funcName(param: type):returnType {
        return something;
    }

    funcName(param: type):void {
        let text: string = "";
        //should not return
    }
}

function aaa(a: string, b?: boolean, c?: number):returnType {
    return something;
}

```
> parameter名字後面加一個 **?** 是代表可以不需要傳遞這個參數的意思，但是只能放在最後

# 進階語法

### public / private / protected

如同C#，TypeScript在class中也可以使用public/private/protected三個修飾符來定義存取範圍層級

```ts
class Class1 {
    public property: type;

    protected func1(): void {

    }

    private func2(): void {

    }
}

class Class2 extends Class1 {
    func3(): void {
        this.func2();
    }
}
```
> 如果未指定存取範圍層級，預設就是public

### 定義介面

```ts
interface ISomething {
    property: type;
    func: () => returnType;
}

class Class1 implements ISomething {
    property: type;
    func(): returnType {

    }
}
```
> 如果你使用VSCode，當你的空Class實作介面後，對著紅色底線按燈泡(或 ```Ctrl + .``` )，他會自動幫你xu,4出該實作的屬性及函式

### 轉換Type
```ts
class Class1 {
    name: string;
}

class Class2 {
    name: string;
    sequence: number;
}

function funcName(param: Class1): Class2 {
    return <Class2>{
        name: param.name,
        sequence: 1
    };
}

// OR

function funcName(param: Class1): Class2 {
    return param as Class2;
}

// OR

function funcName(params: Class1): Class2 {
    return <Class2>params;
}
```
> 注意!! 這個Type的轉換跟C#的轉型不同，請參考 [官方文件](http://www.typescriptlang.org/docs/handbook/basic-types.html#type-assertions)