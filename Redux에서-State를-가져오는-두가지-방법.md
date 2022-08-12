1. Data Fetching을 사용한다.
  - # 해당하는 함수
    - getServerSideProps (미시도)
    - getStaticProps (시도 완료)
      - wrapper.getStaticProps 에서 받아온 store는 새롭개 store를 복제시켜 ```initialStateFromGSPorGSSR```를 생성한다.
 그래서 store.dispatch를 하면 ```initialStateFromGSPorGSSR```을 업데이트한다. store.getState()할때도 ```initialStateFromGSPorGSSR```에서 데이터를 가져온다.
      - 요약 : initialstate 가져오기만함, 수정안됨

```
export const getStaticProps = wrapper.getStaticProps(store => ({ preview }) => {
  console.log('preview', preview)
  store.dispatch(setTitle('Timothy'))
  const { title } = store.getState()
  return {
    props: { test: title }, // will be passed to the page component as props
  }
});
```

2.  useSelector를 사용한다. 