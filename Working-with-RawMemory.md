To get started with encoding, you will first need to make sure you understand the [ArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer), [TypedArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray), and [DataView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView) objects. Second, you will need two functions like these:
```js
ArrayBuffer.prototype.encodeToString = function() {
    var view = new Uint16Array(this);
    var str = '';
    for (var i = 0; i < view.length; i++) {
        str += String.fromCharCode(view[i]);
    }
    return str;
}

String.prototype.toBuffer = function() {
    var buffer = new ArrayBuffer(this.length * 2);
    var view = new Uint16Array(buffer);
    for (var i = 0, strLen = this.length; i < strLen; i++) {
        view[i] = this.charCodeAt(i);
    }
    return buffer;
}
```

Then you can work with the RawMemory string in binary, using your Memory class.