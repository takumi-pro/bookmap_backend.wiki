## [概要](https://github.com/deepmap/oapi-codegen#overview)
インストール
```bash
go install github.com/deepmap/oapi-codegen/cmd/oapi-codegen@latest
```

コード生成
```bash
oapi-codegen -package petstore petstore-expanded.yaml > petstore.gen.go
```

## [Generated Server Boilerplate](https://github.com/deepmap/oapi-codegen#generated-server-boilerplate)
オブションのパラメータはポインタで渡される。値が渡されなかった場合はnilとなる。
`FindPetsParams`の`Limit`と`Tags`はオプション

```golang
// Parameters object for FindPets
type FindPetsParams struct {
   Tags  *[]string `json:"tags,omitempty"`
   Limit *int32   `json:"limit,omitempty"`
}
```

Limitを必須にした場合は値で渡される

```golang
type FindPetsParams struct {
    Tags  *[]string `json:"tags,omitempty"`
    Limit int32     `json:"limit"`
}
```
