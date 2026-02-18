<h1>WHYNE</h1>

> 사용자가 다양한 와인 리뷰를 확인하고, 구매 여부를 쉽게 판단할 수 있는 와인 리뷰 플랫폼

<h2>담당역할 및 성과</h2>

<h3>랜딩페이지 리뉴얼</h3>

<img
  src="https://github.com/user-attachments/assets/d260df2f-44b8-4df4-9f7e-723f984c6afc"
  alt="portfolio-landing"
  style="width:100%; max-width:100%; height:auto;"
/>

- 와인을 ‘데이트·분위기·경험’과 연결된 브랜드로 정의하고, 다크 톤과 화이트 포인트, serif 폰트를 중심으로 디자인 시안을 재구성했습니다.

- GSAP을 활용해 자동 재생 애니메이션과 스크롤 트리거 인터랙션을 구현하여, 짧은 체류 시간 안에도 브랜드 톤이 직관적으로 전달되도록 연출했습니다.

<h3>공통 무한스크롤 로직</h3>

```javascript
// 공통 무한스크롤 훅 코드
export function useInfiniteScroll<T>({
  queryKey,
  fetchFn,
  enabled = true,
  staleTime = 60 * 1000,
  rootMargin = "200px",
  threshold = 0.1,
}: UseInfiniteScrollOptions<T>) {
  const observerRef = useRef<HTMLDivElement>(null);

  const queryResult = useInfiniteQuery({
    queryKey,
    queryFn: ({ pageParam }) => fetchFn(pageParam),
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    initialPageParam: undefined,
    enabled,
    staleTime,
  });

  const { fetchNextPage, hasNextPage, isFetchingNextPage } = queryResult;

  useEffect(() => {
    if (!observerRef.current || !hasNextPage || isFetchingNextPage || !enabled) return;

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting) fetchNextPage();
      },
      { threshold, rootMargin }
    );

    observer.observe(observerRef.current);
    return () => observer.disconnect();
  }, [hasNextPage, isFetchingNextPage, fetchNextPage, enabled, threshold, rootMargin]);

  const allItems = queryResult.data?.pages.flatMap((p) => p.list) ?? [];

  return { ...queryResult, allItems, observerRef };
}
```

- 리뷰, 등록 와인, 마이페이지 등 여러 화면에서 동일하게 사용되는 무한 스크롤 로직을 하나의 훅으로 통합했습니다.

- React Query의 useInfiniteQuery와 IntersectionObserver를 활용하여 커서 기반 자동 페이징을 구현했습니다.

</br>

<h2>문제해결 과정 및 성과</h2>

<h3>Storybook 파이프라인 최적화 (Chromatic 조건부 실행)</h3>

<mark>문제 상황</mark>

- Storybook UI 변경 여부와 관계없이 모든 PR에서 Chromatic이 실행되면서, 불필요한 빌드가 반복되고 CI 시간이 증가하는 문제가 있었습니다.

- 디자인 수정이 없는 로직 변경 PR에서도 동일하게 실행되어, 리뷰 속도가 느려지고 Chromatic 무료 티어 스냅샷 한도가 빠르게 소진되는 상황이 발생했습니다.

<mark>문제 원인</mark>

- GitHub Actions 워크플로우에서 Chromatic 작업이 **브랜치나 라벨 조건 없이 항상 실행**되도록 설정되어 있었습니다.

- Storybook/디자인 관련 변경이 있는지와 무관하게, PR이 생성되거나 동기화되면 매번 Chromatic 빌드가 수행되었습니다.

<mark>문제 해결방법</mark>

```yaml
jobs:
  chromatic:
    # develop 브랜치이거나, PR에 chromatic 라벨이 있을 때만 실행
    if: |
      github.ref == 'refs/heads/develop' ||
      contains(github.event.pull_request.labels.*.name, 'chromatic')

    steps:
      - uses: actions/checkout@v4

      - run: yarn

      - uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          token: ${{ secrets.GITHUB_TOKEN }}
```

- 기준 브랜치를 develop로 두고, 해당 브랜치에 푸시될 때는 항상 Chromatic을 실행하도록 유지했습니다.

- 그 외 브랜치의 PR에서는, 리뷰어/작성자가 chromatic 라벨을 직접 추가한 경우에만 Chromatic을 실행하도록 조건부 실행을 추가했습니다.

- 이를 통해 Storybook/디자인 변경이 포함된 PR에만 선택적으로 시각 회귀 테스트를 수행할 수 있도록 했습니다.

<mark>아쉬운 점</mark>

- Chromatic 실행 결과(빌드 링크, 변경 스냅샷 요약)를 PR 코멘트로 자동 남기도록까지는 확장하지 못해, 추후 워크플로우를 더 발전시킬 여지가 남아 있습니다.

</br>

<h3>낙관적 업데이트 적용 (Optimistic Update)</h3>

<mark>문제 상황</mark>

- 좋아요 기능은 실패 가능성이 낮고, 실패 시에도 상태를 되돌릴 수 있는 인터랙션임에도 불구하고, 서버 응답 이후에 UI를 업데이트하도록 구현되어 있었습니다.

- 이로 인해 네트워크 지연 시 사용자 클릭에 대한 즉각적인 피드백이 제공되지 않는 문제가 있었습니다.

<mark>문제 원인</mark>

- 좋아요 인터랙션의 특성을 고려해 낙관적 업데이트가 적합하다고 판단했습니다.

- TanStack Query의 `onMutate`, `onError`를 활용하여 클릭 즉시 캐시를 업데이트하고, 요청 실패 시 이전 상태로 롤백하도록 구현했습니다.

- 이를 통해 사용자에게 빠른 인터랙션 피드백을 제공하도록 개선했습니다.

<mark>문제 해결방법</mark>

```ts
onMutate: async (nextLike) => {
  await queryClient.cancelQueries({ queryKey: ["wine", wineId] });
  const previous = queryClient.getQueryData(["wine", wineId]);

  queryClient.setQueryData(["wine", wineId], (old) => ({
    ...old,
    reviews: old.reviews.map((item) =>
      item.id === reviewId ? { ...item, isLiked: nextLike } : item
    ),
  }));

  return { previous };
};

onError: (_err, _nextLike, context) => {
  if (context?.previous) {
    queryClient.setQueryData(["wine", wineId], context.previous);
  }
};
```

- 좋아요 버튼을 클릭하면 서버 응답을 기다리지 않고, 즉시 캐시 데이터를 업데이트하도록 구현했습니다.

- onMutate에서 기존 데이터를 저장해두고 UI를 먼저 변경하며, 에러 발생 시 이전 상태로 되돌리는 롤백 전략을 적용했습니다.

- 이를 통해 즉각적인 시각적 피드백을 제공하여 사용자 경험을 크게 개선했습니다.

<mark>아쉬운 점</mark>

- 좋아요 개수 변경(count)까지도 동시에 낙관적 업데이트를 적용하고 싶었으나, API 구조가 단일 리뷰 단위가 아니어서 개선 범위를 넓히지 못한 점이 아쉽습니다.

- 추후 리뷰 리스트 전체가 아닌 "리뷰 단일 캐싱 구조"로 리팩토링한다면 더 정교한 낙관적 업데이트를 적용할 수 있을 것으로 보입니다.

- 성공, 실패 여부에 상관없이 실행되는 `onSettled` 메서드를 통해 서버 데이터와 동기화하는 코드를 작성하지 못한게 아쉽습니다. 
