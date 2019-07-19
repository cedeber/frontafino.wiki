```javascript
function Post(props) {
  const data = useFragment(graphql`
    fragment Post_fragment on Post {
      title
      body
    }
  `);

  return (
    <Title>{data.title}</Title>
    <Body body={data.body} />
  );
}
```