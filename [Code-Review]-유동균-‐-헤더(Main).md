# Main Header
- Main page와 Sub page에서 사용할 header component

https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/bd827776-9dd1-4316-962e-d587e5eccc2c



## Header Background
- 설정한 scrollY만큼 scroll되면 `setIsScrolled`로 `isScrolled` 상태 변경
```jsx
// 생략...

useEffect(() => {
  const handleScroll = () => {
    if (window.scrollY > 100) setIsScrolled(true);
    else setIsScrolled(false);
  };
  window.addEventListener("scroll", handleScroll);

  return () => {
    window.removeEventListener("scroll", handleScroll);
  };
}, []);
```

## Search modal
- 검색 아이콘을 클릭하면 Main Header component에서 검색창 열림 상태 변경
https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/d6dba074-5722-4eff-90cc-5b9693d6c68b

```jsx
// 생략...

useEffect(() => {
  if (searchClicked) {
    document.body.style.overflow = "hidden";
  }
  return () => {
    document.body.style.overflow = "auto";
  };
}, [searchClicked]);
```
