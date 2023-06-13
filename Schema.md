Table users {
  id integer [not null, pk]
  username string [not null, unique, indexed]
  password_digest string [not null]
  session_token string [not null, unique, indexed]
}

Table vendors {
  id integer [not null, pk]
  name string [not null, unique, indexed]
  owner_id integer [not null, unique, indexed]
}

Table reviews {
  id integer [not null, pk]
  rating integer [not null]
  body text [not null]
  product_id integer [not null, unique, indexed]
  user_id integer [not null, unique, indexed]
}

Table products {
  id integer [not null, pk]
  title string [not null]
  price integer [not null]
  description text [not null]
  category_id integer [not null, unique, indexed]
  vendor_id integer [not null, unique, indexed]
}

Table favorites {
  id integer [not null, pk]
  favoriteable_type string [not null, indexed]
  favoriteable_id integer [not null, indexed]
}

Table categories {
  id integer [not null, pk]
  name string [not null, indexed]
}

Table cart_items {
  id integer [not null, pk]
  product_id integer [not null, indexed]
  quantity integer [not null]
}