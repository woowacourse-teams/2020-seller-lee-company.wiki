### 게시글

<details>
<summary>게시글 생성(Req)</summary>
<pre>
{
  title: string
  price: number
  category: string
  contents: string
  tags: object
  photos: object
  authorId: number
}
</pre>
</details>

<details>
<summary>피드 조회(Res)</summary>
<pre>
{
  articleId: number
  favoriteCount: number
  tags: object
  photos: object
}
</pre>
</details>

<details>
<summary>게시글 상세 조회(Res)</summary>
<pre>
{
  id: number
  title: string
  category: string
  price: number
  contents: string
  tradeType: string
  tradeState: string
  photos: object
  tags: object
  member: object
  favorite: object
}
</pre>
</details>

### 회원

<details>
<summary>로그인(Req)</summary>
<pre>
{
  email: string
  password: string
}
</pre>
</details>

<details>
<summary>로그인 성공(Res)</summary>
<pre>
{
  id: number
}
</pre>
</details>