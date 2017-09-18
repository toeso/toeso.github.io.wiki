The `index.html` file in the pages root directory serves as landing page and uses a customized layout. The site's home page was moved to the `home` folder. The `paginate_path` has been updated accordingly.

```yml
paginate_path: /home/page:num/
```

In order to keep navigation aligned with the above change, the `breadcrumbs.html` and `masthead.html` includes have been updated. Instead of linking to `{{ site.baseurl }}/` they now link to `{{ site.baseurl }}/home/`.
