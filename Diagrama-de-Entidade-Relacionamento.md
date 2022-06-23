![DRE](https://github.com/brenndha-cabral/blogs-api/blob/main/public/assets/images/der.png)

# Formato das entidades

## Tabela Users:

```json
[
  {
     "id": 1,
     "displayName": "Lewis Hamilton",
     "email": "lewishamilton@gmail.com",
     "image": "https://upload.wikimedia.org/wikipedia/commons/1/18/Lewis_Hamilton_2016_Malaysia_2.jpg"
  },

  /* ... */
]
```

## Tabela BlogPosts:

```json
{
  "id": 21,
  "title": "Latest updates, August 1st",
  "content": "The whole text for the blog post goes here in this key",
  "userId": 14, // Chave estrangeira, referenciando o id de ta tabela `Users`
  "published": "2011-08-01T19:58:00.000Z",
  "updated": "2011-08-01T19:58:51.947Z"
}
```

## Tabela PostsCategories:

```json
{
  "postId": 50, // Chave primária e estrangeira, referenciando o id da tabela `BlogPosts`
  "categoryId": 20 // Chave primária e estrangeira, referenciando o id da tabela `Categories`
}
```

## Tabela Categories:

```json
{
  "id": 18,
  "name": "News"
}
```

&nbsp;
> :information_source: _Os dados acima são fictícios, e estão aqui apenas como exemplo._