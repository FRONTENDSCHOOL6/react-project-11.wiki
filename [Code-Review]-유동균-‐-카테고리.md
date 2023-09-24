# TV프로그램 & 영화 카테고리


## 카테고리별
### TV프로그램
```jsx
useEffect(() => {
  async function fetchData() {
    try {
      const response = await pb.collection("tv").getList(1, 50, {
        filter: `tag.tag='${selectedTag}'`,
        sort: `${sort ? "release" : "likes"}`,
      });

      setData(response);
    } catch (error) {
      throw new Error(error);
    }
  }

  if (selectedTag) {
    fetchData();
  }
}, [selectedTag, sort]);
```


<img width="1701" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/282e6969-c3d0-4021-a7de-983202d15094">

### 영화
```jsx

useEffect(() => {
  async function fetchData() {
    try {
      const response = await pb.collection("movie").getList(1, 50, {
        filter: `tag.tag='${selectedTag}'`,
        sort: `${sort ? "release" : "likes"}`,
      });

      setData(response);
    } catch (error) {
      throw new Error(error);
    }
  }

  if (selectedTag) {
    fetchData();
  }
}, [selectedTag, sort]);

```

<img width="1702" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/82c6913c-6db2-4e0d-96b3-dd7a66d85ddf">

## 장르별
- 드라마
<img width="1686" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/9ef2e009-fb3f-49e9-89a3-98cf1dd977bf">

- 애니메이션
<img width="1672" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/69310e79-ffd2-4a3c-8ba9-9dec962552db">

- 기타...
<img width="1668" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/3b3b2c3d-9378-47d5-bf8d-d7be2add0b9d">


## 인기순/최신순
```jsx
const sortHandler = (bool) => () => {
  setSort(bool);
};

// 생략...

const response = await pb.collection("movie").getList(1, 50, {
  filter: `tag.tag='${selectedTag}'`,
  sort: `${sort ? "release" : "likes"}`,
});
```

### 인기순
<img width="1631" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/43ce048f-a41d-42d2-9557-48b5ba7629b5">

### 최신순
<img width="1629" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/6ca4db47-b93b-4a64-bfd1-7e8a94bdebad">

