# Latest Release 최신 배포판 最新ビルド
~~Beta 0.9 (2018-08-05) for Windows & .NET framework 4.0+~~
* Due to Twitter's new video page design, TwArImg cannot download videos. **Do not use this version.**
* 트위터의 영상 페이지 변경으로 인해 영상 다운로드가 되지 않습니다. **이 버전을 사용하지 마세요.**
* ツイーターの動画のページデザイン変更で動画のダウンロードができなくなりました。**このバージョンは使えません。**



[Stable 0.8b (2016-10-19) for Windows & .NET framework 4.0+](https://drive.google.com/open?id=0B-OLaFifMbQDZlh1LUZzNFRZc2M)
* Only Photos can be downloaded
* 사진만 다운로드 가능합니다.
* 写真だけダウンロードできます。

Powered by [Newtonsoft Json.NET](http://www.newtonsoft.com/json)

Packaging by [Costura.Fody](https://github.com/Fody/Costura)

This software uses libraries from the [FFmpeg project](https://ffmpeg.org/) under the LGPLv2.1

# License 라이센스 ライセンス
LGPLv2.1 (its because TwArImg being use FFmpeg compiled with --non-gpl flag)

# Twitter Archive 트위터 아카이브 ツイーターアーカイブ
https://twitter.com/settings/account#tweet_export

# Limitations 한계 限界
* 0. TwArImg could not save media(s) or profile images. Feel free to try again, as no redundant download files that downloaded already will not occur.
* 0. 일시적으로 미디어나 프사를 저장하지 못할 수도 있습니다. 여러번 시도하시더라도 이미 다운로드 받은 것에 대한 추가적인 다운로드는 이루어지지 않습니다.
* 0. 一時にメディアやプロフィール写真をダウンロードできない場合は、もう一度トライおねがいします。成功にダウンロードされたファイルはもうダウンロードしないので安心してもよいです。
* 1. After Download, twitter archive will not show videos. Videos in that case also been downloaded.
* 1. 작업이 끝나고 해당 트위터 아카이브의 동영상이 표시되지 않을 것입니다. 그러나 다운로드는 완료되어 있을 겁니다.
* 1. 作業が完了すると、ツイーターアーカイブの動画が表示されない。　その場合でもダウンロードは完了されているはずです。
* ~~2. There might be corrupted mp4 files that no audio, no video, or neither. This is due to that video doesn't encoded with H264 and AAC. If you find that corrupted video file, please send me a ticket with corrupted mp4 file name.~~
* ~~2. 동영상 파일 다운로드는 완료되었으나, 소리나 영상이 나오지 않을 수 있습니다. H264, AAC 이 두가지 코덱을 벗어난 영상파일은 아직 대응되어 있지 않으므로 찾으셨다면 깨진 파일 이름과 함께 제보 부탁드립니다.~~
* ~~2. 動画のダウンロードは完了ですが、そのMP4ファイルに映像や音が入れていない場合がありあす。H264やAAC以外のコデックの動画はまた対応されていません。そのときはファイルの名前の情報を提供してまらえます。~~
* ~~3. Cannot download some video which posted by a protected account that you don't follow.~~ 
* ~~3. 팔로우 중이 아닌 프로텍트 계정의 영상을 가져오지 못합니다.~~
* ~~3. フォローしていない非公開アカウントのツイートの動画をダウンロードできません。~~
* 4. Due to Twitter's new video page design, TwArImg cannot download videos. You can download only photos.
* 4. 트위터의 영상 페이지 변경으로 인해 영상 다운로드가 되지 않습니다. 사진만 다운로드 됩니다.
* 4. ツイーターの動画のページデザイン変更で動画のダウンロードができなくなりました。写真のみダウンロードできます。


#  ChangeLog 새로워진 점 変更事項
## 0.9 (2018-08-05)
* 1. You can download media from protected account you follow.
* 1. 팔로잉 중인 프로텍트 계정의 미디어를 다운로드 할 수 있습니다.
* 1. フォローしている非公開アカウントのメディアをダウンロードすることができます。
* 2. Executable file become more handy due to integrating Newtonsoft.Json.dll into executable thanks to Costura.Fody.
* 2. 실행파일에 Newtonsoft.Json.dll을 통합해 좀 더 가지고 다니기 편해졌습니다. (Thanks to Costura.Fody)
* 2. 執行ファイルがNewtonsoft.Json.dllを吸収して携帯が楽になりました。(Thanks to Costura.Fody)

## 0.8b (2016-10-19)
* 1. Fixed some videos could not be downloaded. 
* 1. 일부 동영상을 다운로드하지 못하던 문제를 고쳤습니다.
* 1. 一部動画のダウンロードができない現象を直りました。

## 0.8a (2016-08-03)
* 1. Now you can exclude retweets from your download.　Please remember that you can not download if tweet(s) are become protected or deleted later.
* 1. 다운로드에서 리트윗을 제외할 수 있습니다. 나중에 트윗이 프로텍트 되거나 삭제되는 경우 다운로드할 수 없음을 잊지 마세요.
* 1. ダウンロードからリツイートを抜きにすることができます。後でツイートが非公開されるとか削除される場合、ダウンロードできないようになるかもしれません。
