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
<img width="1697" alt="image" src="https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/0d6baf3a-31a0-462e-8bd2-93d5c17f2381">
