## Attribute

    [Slider(1, 10)]     // 1-10, step 1
    [Slider(1, 10, 2)]  // 1-10, step 2

## Template result

    <input type="number" min="1" max="10" step="2" class="isextra" oninput="this.nextElementSibling.value = this.value" />
    <input type="range" min="1" max="10" step="2" class="hasextra" oninput="this.previousElementSibling.value = this.value" />

## Notes

This is display attribute, not validation attribute. It's recommended to use the appropriate `[Range]` validation attribute on the property as well.