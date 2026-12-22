# scoumbourdis/grocery-crud

> PHP **library** for CodeIgniter that generates CRUD screens, for web developers.

## The problem
Writing lists, forms and deletions by hand for every table is repetitive.

## What it actually does
A controller configures `Grocery_CRUD`, which queries the database through its model.
Images are processed by `image_moo` and the output goes into a view.
The README announces CRUD without customizing JavaScript or CSS.

## How it is wired
```mermaid
flowchart TD
  EX["controllers/Examples.php"] --> GC["Grocery_CRUD.php"]
  GC --> CFG["config/grocery_crud.php"]
  GC --> GM["Grocery_crud_model.php"]
  GC --> IM["image_moo.php"]
  GC --> VIEW["views/example.php"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, PHP and CodeIgniter required. Last push in 2021, 234 open issues.

## What it is not
Not a full framework nor a standalone application.
The GPL-3.0 license weighs on redistributing a product.

## Alternatives
Not documented.

## For you
Skip: PHP is outside your stack and the project has no recent activity, with nothing to offer for data.
