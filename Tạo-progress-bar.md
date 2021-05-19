```css
.progressbar {
            display: block;
            width: 100%;
            margin: 100px auto;
            background-color: #3490dc;
            counter-reset: step;

        }

        .progressbar ul {
            list-style: none;
            display: block;
            align-items: center;
            justify-content: space-between;
        }

        .progressbar li {
            display: inline-table;
            position: relative;
            width: 15%;
            text-align: center;
            margin: 15px 0;
        }

        .progressbar li::before {
            display: block;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: #bdbdbd;
            line-height: 50px;
            text-align: center;
            content: counter(step);
            counter-increment: step;
            margin: 5px auto;
            position: relative;
            z-index: 2;
        }

        .progressbar li.active {
            color: green;
            font-weight: bold;
        }

        .progressbar li::after {
            content: "";
            width: 100%;
            height: 5px;
            background-color: #bdbdbd;
            position: absolute;
            top: 30px;
            left: -50%;
            z-index: 1;
            /* background-color:green; */
        }

        .progressbar li:first-child::after {
            content: none;
        }

        .progressbar li.active::before {
            background-color: green;
            color: #fff;
        }

        .progressbar li.active::after {
            background-color: green;
        }
```

```HTML
<div class="container">
        <ul class="progressbar">
            <li class="active">Step 1</li>
            <li class="active">Step 2</li>
            <li class="active">Step 3</li>
            <li class="">Step 4</li>
            <li class="">Step 5</li>
            <li class="">Step 6</li>
        </ul>
    </div>
```