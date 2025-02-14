Welcome to the **Components** documentation. Below, you'll find a list of all available reusable components along with their respective documentation.

## Table

### Exposed Functions/Objects

```html
<template>
    <Table ref="tableRef"></Table>
</template>

<script setup>
const tableRef = ref();

function updateSearchQuery() {
    if (tableRef.value?.search)
        tableRef.value.search = { and: [["title", "=", "test"]] }

    // Execute the updated search
    tableRef.value.search.execute();

    // Reset the search query
    // tableRef.value.search.reset();
}


function deleteItem(id) {
    if (id)
        tableRef.value.delete(id)
    else
        tableRef.value.delete() // it will delete the whole table !!
}
</script>
```

---
