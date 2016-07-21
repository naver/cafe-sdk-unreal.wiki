>해당 기능은 NAVER CAFE SDK 1.4.0 이상부터 지원합니다.

###Callback Listener

* NAVER CAFE SDK에서 제공하는 Callback Listener에 대하여 기술합니다.


--
**콜백 구현 클래스 등록**


```cpp
void ACafeSDKSampleProjectGameMode::InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage)
{
    AGameMode::InitGame(MapName, Options, ErrorMessage);
    
    if (FCafeSDKPluginModule::IsAvailable())
    {
        UCafeSdkBlueprintLibrary::Init("U5ZHoj_OStOHOJ8mec_s", "piPHPA9i4E", 28334359);
        
        //카페 SDK 시작
        FCafeSDKPluginModule::OnCafeSdkStarted.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkStarted);
        
        //카페 SDK 종료
        FCafeSDKPluginModule::OnCafeSdkStopped.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkStopped);
        
        //앱스킴
        FCafeSDKPluginModule::OnCafeSdkClickAppSchemeBanner.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkClickAppSchemeBanner);
        
        //카페 가입
        FCafeSDKPluginModule::OnCafeSdkJoined.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkJoined);
        
        //게시글 등록
        FCafeSDKPluginModule::OnCafeSdkPostedArticle.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkPostedArticle);
        
        //댓글 등록
        FCafeSDKPluginModule::OnCafeSdkPostedComment.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkPostedComment);
        
        //게시글 내 투표
        FCafeSDKPluginModule::OnCafeSdkDidVote.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkDidVote);
        
        //위젯 동영상 녹화 완료
        FCafeSDKPluginModule::OnCafeSdkRecordFinish.AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnCafeSdkRecordFinish);
        
        //스크린샷
        GEngine->GameViewport->OnScreenshotCaptured().AddUObject(this,
            &ACafeSDKSampleProjectGameMode::OnScreenshotCaptured);
    }
}

```


--
**1. 카페SDK 시작**

네이버카페SDK 실행 콜백입니다.

static FOnCafeSdkStarted OnCafeSdkStarted;

```cpp

   // SDK 시작 리스너 콜백.
void ACafeSDKSampleProjectGameMode::OnCafeSdkStarted()
{
    ShowMessage("OnCafeSdkStarted");
}

```


--
**2. 카페SDK 종료**

네이버카페SDK 종료 콜백입니다.

static FOnCafeSdkStopped OnCafeSdkStopped;

```cpp

   // SDK 종료 리스너 설정.
void ACafeSDKSampleProjectGameMode::OnCafeSdkStopped()
{
    ShowMessage("OnCafeSdkStopped");
}
```


--
**3. 앱스킴**

앱스킴 콜백입니다.(Android)

static FOnCafeSdkClickAppSchemeBanner OnCafeSdkClickAppSchemeBanner;

```cpp

   // 앱스킴 터치 리스너 설정.
void ACafeSDKSampleProjectGameMode::OnCafeSdkClickAppSchemeBanner(const FString& AppScheme)
{
    FString Message = FString::Printf(TEXT("OnCafeSdkClickAppSchemeBanner: %s"), *AppScheme);
    ShowMessage(Message);
}
```



--
**4. 카페 가입**

카페 가입 콜백입니다.

static FOnCafeSdkJoined OnCafeSdkJoined;

```cpp

   // 카페 가입 리스너를 설정.
void ACafeSDKSampleProjectGameMode::OnCafeSdkJoined()
{
    ShowMessage("OnCafeSdkJoined");
}
```

--
**5. 게시글 등록**

게시글 등록 콜백입니다.

static FOnCafeSdkPostedArticle OnCafeSdkPostedArticle;

```cpp

   /** 게시글 등록 Listener를 설정.
     * @param menuId 게시글이 등록된 menuId
     * @param imageCount 첨부한 image 갯수
     * @param videoCount 첨부한 video 갯수
     **/
void ACafeSDKSampleProjectGameMode::OnCafeSdkPostedArticle(int32 MenuId, int32 ImageCount, int32 VideoCount)
{
    FString Message = FString::Printf(TEXT("OnCafeSdkPostedArticle: %d, %d, %d"), MenuId, ImageCount, VideoCount);
    ShowMessage(Message);
}
```


--
**6. 댓글 등록**

댓글 등록 콜백입니다.

static FOnCafeSdkPostedComment OnCafeSdkPostedComment;

```cpp

   // 댓글 등록 리스너를 설정.
void ACafeSDKSampleProjectGameMode::OnCafeSdkPostedComment(int32 ArticleId)
{
    FString Message = FString::Printf(TEXT("OnCafeSdkPostedComment: %d"), ArticleId);
    ShowMessage(Message);
}
```


--
>해당 기능은 NAVER CAFE SDK 1.7.0 이상부터 지원합니다.

**7. 투표 완료**

투표 완료 콜백입니다.

투표가 있는 게시글에서 투표를 하였을 시 발생합니다.

static FOnCafeSdkDidVote OnCafeSdkDidVote;

```cpp

   // 투표 완료 리스너를 설정.
void ACafeSDKSampleProjectGameMode::OnCafeSdkDidVote(int32 ArticleId)
{
    FString Message = FString::Printf(TEXT("OnCafeSdkDidVote: %d"), ArticleId);
    ShowMessage(Message);
}
```


--
>해당 기능은 NAVER CAFE SDK 1.6.0 이상부터 지원합니다.

**8. 위젯 스크린샷 버튼 클릭**

위젯 스크린샷 버튼 클릭 Listener를 등록합니다. [[위젯|[한] 위젯]]을 참조해 주세요.

위젯에서 스크린샷 버튼을 클릭 시에 발생하는 이벤트. 

(해당 이벤트에 스크린샷을 찍는 기능을 넣어야 스크린샷이 동작합니다)


static FOnScreenshotCaptured& OnScreenshotCaptured()
```cpp

  /**
   * 위젯 스크린샷 버튼 클릭 리스너를 설정합니다.
   */
void ACafeSDKSampleProjectGameMode::OnScreenshotCaptured(int32 Width, int32 Height, const TArray<FColor>& Colors)
{
    auto Bitmap = TArray<FColor>(Colors);
    GetHighResScreenshotConfig().MergeMaskIntoAlpha(Bitmap);
    
    FIntRect SourceRect(0, 0, GScreenshotResolutionX, GScreenshotResolutionY);
    if (GIsHighResScreenshot)
    {
        SourceRect = GetHighResScreenshotConfig().CaptureRegion;
    }
    
    FString ScreenshotName = FScreenshotRequest::GetFilename();
    
    if (!FPaths::GetExtension(ScreenshotName).IsEmpty())
    {
        ScreenshotName = FPaths::GetBaseFilename(ScreenshotName, false);
        ScreenshotName += TEXT(".png");
    }
    
    // Save the contents of the array to a png file.
    TArray<uint8> CompressedBitmap;
    FImageUtils::CompressImageArray(Width, Height, Bitmap, CompressedBitmap);
    FFileHelper::SaveArrayToFile(CompressedBitmap, *ScreenshotName);
    
#if PLATFORM_ANDROID
    extern FString GFilePathBase;
    FString BasePath = GFilePathBase + TEXT("/UE4Game/") + FApp::GetGameName() + TEXT("/") + FApp::GetGameName() + TEXT("/Saved/Screenshots/");
    FString ScreenshotPath = FPaths::ConvertRelativePathToFull(BasePath, ScreenshotName);
    UCafeSdkBlueprintLibrary::StartImageWrite(-1, "", "", TEXT("file://") + ScreenshotPath);
#elif PLATFORM_IOS
    FString Result = ScreenshotName;
    Result.ReplaceInline(TEXT("../"), TEXT(""));
    Result.ReplaceInline(TEXT(".."), TEXT(""));
    Result.ReplaceInline(FPlatformProcess::BaseDir(), TEXT(""));
    
    FString WritePathBase = FString([NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES) objectAtIndex:0]) + TEXT("/");
    UCafeSdkBlueprintLibrary::StartImageWrite(-1, "", "", WritePathBase + Result);
#endif
}

```


--
>해당 기능은 NAVER CAFE SDK 1.7.0 이상부터 지원합니다.

**9. 녹화 완료**

녹화 완료 콜백입니다.

녹화 완료시 이벤트가 발생합니다.

static FOnCafeSdkRecordFinish OnCafeSdkRecordFinish;

```cpp

  /** 녹화 완료 리스너 등록
   * 동영상 녹화 기능을 사용 할지 결정한다
   *
   * @param uri 동영상이 녹화된 파일 경로에 대한 uri
   */
void ACafeSDKSampleProjectGameMode::OnCafeSdkRecordFinish(const FString& FileUri)
{
    UCafeSdkBlueprintLibrary::StartVideoWrite(5, TEXT("subject"), TEXT("text"), FileUri);
}
```