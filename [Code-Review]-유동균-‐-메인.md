# MainPgae Carousel
- Swiper를 이용해 Slider 제작

https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/80d13fc2-4dea-481c-96e7-b5c32592fd51
- Navigation prev, next 버튼 클릭 시 해당 이미지로 이동 및 키보드 접근성 개선
```jsx
  <div
    id="MainCarouselPrev"
    className="swiper-button-prev"
    tabIndex="0"
    role="button"
    aria-label="Previous slide"
    onMouseDown={handleAction("prev")}
    onKeyDown={handleAction("prev")}
  />
  <div
    id="MainCarouselNext"
    className="swiper-button-next"
    tabIndex="0"
    role="button"
    aria-label="Next slide"
    onMouseDown={handleAction("next")}
    onKeyDown={handleAction("next")}
  />
```
- 재생 일시정지 버튼 클릭 시 재생/일시정지 기능 구현 및 키보드 접근성 개선 
```jsx
 const handleAutoplay = () => {
   if (swiperRef.current && swiperRef.current.swiper) {
     if (isPlaying) {
       swiperRef.current.swiper.autoplay.stop();
     } else {
       swiperRef.current.swiper.autoplay.start();
     }
     setIsPlaying(!isPlaying);
   }
 };

 // 생략...

 <button
    id="carouselControll"
    type="button"
    onClick={handleAutoplay}
    aria-label="재생/정지"
  >
    {isPlaying ? <PauseIcon /> : <PlayIcon />}
  </button>
```
- Pagination 클릭 시 해당 이미지로 이동 및 키보드 접근성 개선



# MainPage Contents Slide
- Swiper를 이용해 Slider 제작

https://github.com/FRONTENDSCHOOL6/react-project-11/assets/103430498/127af129-cecc-4994-8b8e-d90bef12d812
- props로 pockethost에 전달할 filter 작성
```jsx
// page/Home.jsx

  // 생략...
 
  <section>
    <Program tagTitle="티빙 TOP 20 프로그램" ranking />
    <Program tagTitle="티빙 TOP 20 영화" ranking isMovie />
    <AddBanner imageNum={2} />
    <Program
      tagTitle="지금 방영중인 인기 예능"
      nowBroad
      filter={"tag.tag='예능'"}
    />
    <Program tagTitle="코미디 영화" isMovie filter={"tag.tag='코미디'"} />
    <Program
      tagTitle="지금 방영중인 인기 드라마"
      nowBroad
      filter={"tag.tag='드라마'"}
    />
    <AddBanner imageNum={1} />
    <Program
      tagTitle="파라마운트+ TOP 20 프로그램"
      ranking
      filter={"broadcasting='Paramount+'"}
    />
    <Program tagTitle="음악 예능" filter={"tag.tag='음악'"} />
    <Program
      tagTitle="티빙 오리지널"
      isTving
      filter={"broadcasting='TVING'"}
    />
  </section>
```
- `useQuery`를 이용해 이미지 캐싱
```jsx
// src/components/Program.jsx

// 생략...

const {
  isLoading,
  error,
  data: items,
} = useQuery(["items", filter, ranking, isMovie, nowBroad], async () => {
  const response = !isMovie
    ? await pb.collection("tv").getList(1, ranking ? 20 : 30, {
        expand: "tag",
        sort: `${nowBroad ? "-release" : "-likes"}`,
        filter: `${filter || ""}`,
      })
    : await pb.collection("movie").getList(1, ranking ? 20 : 30, {
        expand: "tag",
        sort: "-likes",
        filter: `${filter || ""}`,
      });
  return response.items;
});

useEffect(() => {
  setData(items);
}, [items]);

if (isLoading)
  return <Spinner isOpen={true} message="이미지를 로딩 중입니다." />;

if (error) return "An error has occurred: " + error.message;

```