# Getting started with JaSerializer in a Phoenix web application

This page shows you how to use the Phoenix JSON generator and update it to work with JaSerializer.

## Use Phoenix generator to create schema, context, controller, view (serializer), and tests

```
mix phx.gen.json Blog Article articles body:text
```

## Update controller to render "json-api" instead of "json"

lib/my_app_web/controllers/article_controller.ex

```diff
defmodule MyAppWeb.ArticleController do
  use MyAppWeb, :controller

  alias MyApp.Blog
  alias MyApp.Blog.Article

  action_fallback MyAppWeb.FallbackController

  def index(conn, _params) do
    articles = Blog.list_articles()
-    render(conn, "index.json", articles: articles)
+    render(conn, "index.json-api", articles: articles)
  end

  def create(conn, %{"article" => article_params}) do
    with {:ok, %Article{} = article} <- Blog.create_article(article_params) do
      conn
      |> put_status(:created)
      |> put_resp_header("location", Routes.article_path(conn, :show, article))
-      |> render("show.json", article: article)
+      |> render("show.json-api", article: article)
    end
  end

  def show(conn, %{"id" => id}) do
    article = Blog.get_article!(id)
-    render(conn, "show.json", article: article)
+    render(conn, "show.json-api", article: article)
  end

  def update(conn, %{"id" => id, "article" => article_params}) do
    article = Blog.get_article!(id)

    with {:ok, %Article{} = article} <- Blog.update_article(article, article_params) do
-      render(conn, "show.json", article: article)
+      render(conn, "show.json-api", article: article)
    end
  end

  def delete(conn, %{"id" => id}) do
    article = Blog.get_article!(id)

    with {:ok, %Article{}} <- Blog.delete_article(article) do
      send_resp(conn, :no_content, "")
    end
  end
end
```

## Update view/serializer to use JaSerializer.PhoenixView and DSL

lib/my_app_web/views/article_view.ex

```diff
defmodule MyAppWeb.ArticleView do
  use MyAppWeb, :view
-  alias MyAppWeb.ArticleView
+  use JaSerializer.PhoenixView

-  def render("index.json", %{articles: articles}) do
-    %{data: render_many(articles, ArticleView, "article.json")}
-  end
-
-  def render("show.json", %{article: article}) do
-    %{data: render_one(article, ArticleView, "article.json")}
-  end
-
-  def render("article.json", %{article: article}) do
-    %{id: article.id,
-      body: article.body}
-  end
+  attributes [:body]
end
```