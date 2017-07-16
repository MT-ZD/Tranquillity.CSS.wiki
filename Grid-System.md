To start using grid system you need to put your element in a row. To do that you need to create **`div`** with **`tr-r`** class. To create grid element simply use **`tr-c`** with your size eg. **`tr-c-1-4`**.

When you are using grid system you can specify device on which your element should be displayed by adding **`m-`** for mobile, **`t-`** for tablet, **`ms-`** for medium screen (1024px), **`ls-`** for large screen (1440px) and **`xs-`** for extra large screen (2560px) before **`tr-c`** eg. **`ls-tr-c-3-10`**.

Example code:
```
<div class="tr-r">
    <div class="tr-c-1-4">
        This div is 1/4 size of the page.
    </div>
    <div class="tr-c-1-6">
        This div is 1/6 size of the page.
    </div>
    <div class="tr-c-1-12">
        This div is 1/12 size of the page.
    </div>
</div>
```

Available **`tr-c`** sizes:
- 1
- 1-1
- from 1-2 to 2-2
- from 1-3 to 3-3
- from 1-4 to 4-4
- from 1-5 to 5-5
- from 1-6 to 6-6
- from 1-8 to 8-8
- from 1-10 to 10-10
- from 1-12 to 12-12
