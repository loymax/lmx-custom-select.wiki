```css
.customSelect {
    position: relative;
    display: inline-block;
    vertical-align: top;
    width: 150px;
}

.no-mobile .customSelect select {
    display: block;
    position: absolute;
    left: -9999px;
    top: -9999px;
    visibility: hidden;
    opacity: 0;
    pointer-events: none;
}

.mobile .customSelect select {
    position: absolute;
    left: 0;
    top: 0;
    width: 100%;
    opacity: 0.01;
    height: 100%;
}

.customSelect input {
    width: 100%;
    -webkit-box-sizing: border-box;
    box-sizing: border-box;
}

.customSelect-list {
    width: 100%;
    padding: 0;
    background: white;
}

.customSelect-item {
    height: 30px;
    line-height: 30px;
    text-align: center;
    cursor: pointer;
    list-style-type: none;
}

.customSelect-item._disabled {
    cursor: default;
    color: #e0e0e0;
}

.customSelect-item:not(._disabled):hover {
    background-color: rgba(240, 76, 35, .1);
}

.customSelect-selected._disabled {
    color: #e0e0e0;
}

.customSelect-scroller__wrapper {
    height: 200px;
    width: 100%;
    position: absolute;
    z-index: 1;
    overflow: hidden;
    border: 1px solid #d9d9d9;
    border-top: 0;
    border-radius: 0 0 5px 5px;
    margin-top: -2px;
    -webkit-box-sizing: border-box;
    box-sizing: border-box;
}

.customSelect-scroller__wrapper._hide {
    left: -9999px;
    top: -9999px;
}

.customSelect-scroller__wrapper:not(._scrollbar):not(._hide) {
    height: auto;
}

.customSelect-scroller {
    overflow-y: scroll;
    height: inherit;
    -webkit-overflow-scrolling: touch;
}

.customSelect-scroller::-webkit-scrollbar {
    width: 0;
}

._scrollbar .customSelect-scroller__track {
    position: absolute;
    right: 4px;
    top: 4px;
    bottom: 4px;
    width: 6px;
}

.customSelect-scroller__bar {
    position: absolute;
    z-index: 1;
    width: inherit;
    border-radius: 3px;
    background: #f04c23;
    pointer-events: auto;
}
```