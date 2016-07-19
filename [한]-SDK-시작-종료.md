###SDK 시작/종료

* NAVER CAFE SDK를 시작/종료하기 위한 메소드에 대하여 기술합니다.



--
**1. StartHome**

네이버카페SDK를 기본 탭(home)으로 실행

static void StartHome()

```cpp

   /**
   * home 탭으로 시작.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartHome();
```

--
**2. StartNotice**

네이버카페SDK를 공지 탭(notice)으로 실행

static void StartNotice()

```cpp

   /**
   * notice 탭으로 시작.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartNotice();
```

--
**3. StartEvent**

네이버카페SDK를 이벤트 탭(event)으로 실행

static void StartEvent()

```cpp

   /**
   * event 탭으로 시작.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartEvent();
```

--
**4. StartMenu**

네이버카페SDK를 메뉴 탭(menu)으로 실행

static void StartMenu()

```cpp

   /**
   * menu 탭으로 시작.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartMenu();

```

--
**5. StartMenu(특정 게시판)**

네이버카페SDK를 특정 게시판으로 실행

static void StartMenu(int32 menuId)

```cpp

   /**
   * 특정 menu 탭으로 시작.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartMenuById(int32 MenuId);
```


--
**6. StartProfile**

네이버카페SDK를 프로필 탭(profile)으로 실행

static void StartProfile()

```cpp

   /**
   * profile 탭으로 시작.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartProfile();
```


--
**7. StartWrite**

네이버카페SDK를 글쓰기 작성 화면으로 실행

static void StartWrite(int32 MenuId, FString Subject, FString Text)

```cpp

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartWrite(int32 MenuId, FString Subject, FString Text);

```


--
**8. StartImageWrite**

네이버카페SDK를 이미지 첨부 글쓰기 작성 화면으로 실행

static void StartImageWrite(int32 MenuId, FString Subject, FString Text, FString ImageUri)

```cpp

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   * @param imageUri 유효한 경로이면 이미지를 첨부하여 글쓰기 화면에 진입합니다.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartImageWrite(int32 MenuId, FString Subject, FString Text, FString ImageUri);

```


--
**9. StartVideoWrite**

네이버카페SDK를 동영상 첨부 글쓰기 작성 화면으로 실행

static void StartVideoWrite(int32 MenuId, FString Subject, FString Text, FString VideoUri)


```cpp

   /**
   * 글쓰기 작성화면 시작.
   *
   * @param menuId 메뉴 아이디를 세팅하면, 해당 메뉴를 선택한 상태로 글쓰기 화면에 진입합니다. (설정하지 않을 경우 -1)
   * @param subject 게시글 제목 (null이면 빈 제목으로 진입)
   * @param text 본문 (null이면 빈 본문으로 진입)
   * @param videoUri 유효한 경로이면 동영상을 첨부하여 글쓰기 화면에 진입합니다.
   */
    UFUNCTION(BlueprintCallable, Category = "Naver CafeSdk")
    static void StartVideoWrite(int32 MenuId, FString Subject, FString Text, FString VideoUri);

```