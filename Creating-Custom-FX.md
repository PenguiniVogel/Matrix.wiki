**If you haven't already, I would suggest you reading [Embedding Matrix](https://github.com/FelixVogel/Matrix/wiki/Embedding-Matrix) first in order to get to know the base!**

---

Creating Custom FX is pretty straightforward `(if you have used TypeScript before and you know how to use the HTML canvas)` <br />
<br />
TypeScript: <br />

> Don't forget to include the reference path to `matrix.d.ts` to make your life easier!

```TypeScript
///<reference path="matrix.d.ts"/>

class MyCustomFX extends MatrixFX.FX {
  
  private mona_lisa: HTMLImageElement;  

  // you could define your own canvas in the constructor, but if you don't one is provided
  constructor() {
    super();

    mona_lisa = document.createElement('img');
    mona_lisa.src = '../..';
  }

  public render(interval: number, width: number, height: number) {
    // You can render anything here to the canvas, it will later get composited into the actual matrix canvas.
    this.ctx.drawImage(this.mona_lisa, 0, 0, width, height);
  }

}
```
You can view a demo of this specific FX example [here](https://felixvogel.github.io/Matrix/examples/MonaLisaFX/index.html) <br />
> [source](https://github.com/FelixVogel/Matrix/blob/master/examples/MonaLisaFX/script.ts)

---

Remember, your FX does ***not*** directly affect the matrix behaviour, in short, all your FX does is coloring the matrix canvas. <br />
You can view my builtin FX: <br/>
* [BasicColumnFX](https://github.com/FelixVogel/Matrix/blob/master/sources/MatrixFX.ts#L38)
* [BasicLetterFX](https://github.com/FelixVogel/Matrix/blob/master/sources/MatrixFX.ts#L59)