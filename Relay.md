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

- [Relay hooks](https://github.com/relay-tools/relay-hooks)
- [ESLint Relay](https://github.com/relayjs/eslint-plugin-relay)