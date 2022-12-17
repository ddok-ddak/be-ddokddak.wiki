# Springboot
스프링부트를 사용하면서 발생하는 이슈를 모아둡니다.

## 스프링 시큐리티 오류 혹은 이슈

### allowCredentials with wildcard
<img width="689" alt="image" src="https://user-images.githubusercontent.com/62924471/206460631-4a959597-69d1-4f0c-a07f-b2a047826899.png">

- When allowCredentials is true, allowedOrigins cannot contain the special value "*" since that cannot be set on the "Access-Control-Allow-Origin" response header.

  - 명쾌한 에러 메시지
  - 테스트 프로파일이라 간단히 "*" 와일드카드로 지정해두었으나, 크레덴셜 옵션 설정으로 인해 오류가 발생
  - 해결을 위 'http://localhost:3000' 와 같이 허용 주소를 지정

    <img width="342" alt="image" src="https://user-images.githubusercontent.com/62924471/206464131-0a7e7004-8334-4120-8e0d-94bb77884a79.png">

### csrf (one of default setting)

<img width="710" alt="image" src="https://user-images.githubusercontent.com/62924471/206464694-d6184375-3f47-434d-8113-982edf005b31.png">

- 디폴트 시큐리티 설정에서 @WithMockUser를 활용한 프레젠테이션 레이어 테스트 코드 작성 시 위와 같은 상황이 발생하였습니다.
- Invalid CSRF token found for http://localhost/api/v1/categories/3
  - 명백한 로그 메세지
  - csrf 토큰은 프로젝트에서 활용하지 않을 예정 (session 방식이 아닌 jwt 토큰 방식으로 구현 예정이기 때문)이므로 일단 SecurityConfig 파일에 이에 대한 설정을 작성하는 것으로 해결하였습니다.
  - csrf 토큰을 활용하는 경우라면 아래와 같이 테스트 코드 작성 가능합니다.
  
    ```java

    @WithMockUser
    @DisplayName("카테고리 아이디에 따라 해당 카테고리를 비활성화 데이터로 변경")
    @Test
    void deleteCategoryById() throws Exception {

        // when, then
        mockMvc.perform(delete("/api/v1/categories/3").with(csrf()))
                  .andExpect(status().isOk())
                  .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_JSON))
                  .andDo(print());
    }

    ```