# shopify
shopify功能修改
assign featured_media = product.featured_media

if collection.handle == 'men' and product.metafields.custom.men != blank
  assign featured_media = product.metafields.custom.men.value
elsif collection.handle == 'women' and product.metafields.custom.women != blank
  assign featured_media = product.metafields.custom.women.value
elsif collection.handle == 'boy' and product.metafields.custom.boy != blank
  assign featured_media = product.metafields.custom.boy.value
elsif collection.handle == 'girl' and product.metafields.custom.girl != blank
  assign featured_media = product.metafields.custom.girl.value
elsif product.metafields.custom.card_image != blank
  assign featured_media = product.metafields.custom.card_image.value
endif
