# 무한스크롤
무한스크롤 기능은 다른 3rd-party-plugin/api 없이 자바스크립트 내장API로 구현 가능합니다.
<details>
  <summary>예제 코드</summary>

  ```js
const observer = new IntersectionObserver(function(entries) {
  if (entries[0].isIntersecting === true) {
    alert("Infinite scroll event will be triggered.");
  }}, { threshold: [0.2] });

// Trigger fires when DOM is fully loaded
document.addEventListener('readystatechange', event => {
  if (event.target.readyState === "complete") {
    observer.observe(document.getElementById("footerTop"));
  }
});
```
</details>


References: 
1. https://usefulangle.com/post/118/javascript-intersection-observer
2. https://usefulangle.com/post/113/javascript-detecting-element-visible-during-scroll