# Search Modal
<img width="1708" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/a8d75a85-6373-4326-ba10-af0c83c892ee">


- 검색어 입력시 검색어에 관한 TV, 영화 프로그램 추천
```jsx
const tvQuery = useQuery(["tvData", searchInput], async () => {
  const response = await pb.collection("tv").getList(1, 50, {
    expand: "tag",
    filter: `title?~'${searchInput}' || actor?~'${searchInput}' || creator?~'${searchInput}'`,
  });
  return response;
});

const movieQuery = useQuery(["movieData", searchInput], async () => {
  const response = await pb.collection("movie").getList(1, 50, {
    expand: "tag",
    filter: `title?~'${searchInput}' || actor?~'${searchInput}' || creator?~'${searchInput}'`,
  });
  return response;
});
```
<img width="1713" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/172514a1-0dc7-4dc5-8c91-530a07badcd2">

- 최근 검색어 저장
```jsx
const {
  storageData: recentSearches,
  update,
  removeItem,
  remove,
} = useStorage("recentSearches", []);

const handleSearch = (event) => {
  event.preventDefault();
  if (searchInput.trim() !== "") {
    update([...recentSearches, searchInput]);
    inputRef.current.value = "";
    setSearchInput("");
    navigate(`/search/${searchInput}`);
  }
};

const handleSearchInput = (event) => {
  event.preventDefault();
  setSearchInput(event.target.value);
};
```

# Search Page
`https://taingeleven.netlify.app/search/유해진`
<img width="1660" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/7a4b0ad5-040a-4569-9751-fcd27c476fef">

```jsx
const { searchResult } = useParams();

// 생략...

useEffect(() => {
  let isMounted = true;
  const abortController = new AbortController();
  const { signal } = abortController;

  async function fetchData() {
    try {
      const response = await pb.collection("tv").getList(
        1,
        50,
        {
          expand: "tag",
          filter: `title?~'${searchResult}' || actor?~'${searchResult}' || creator?~'${searchResult}'`,
        },
        { signal }
      );

      const responseMovie = await pb.collection("movie").getList(
        1,
        50,
        {
          expand: "tag",
          filter: `title?~'${searchResult}' || actor?~'${searchResult}' || creator?~'${searchResult}'`,
        },
        { signal }
      );

      if (isMounted) {
        setData(response);
        setMovieData(responseMovie);
      }
    } catch (error) {
      throw new Error(error);
    }
  }

  if (searchResult) fetchData();

  return () => {
    isMounted = false;
    abortController.abort();
  };
}, [searchResult]);
```

