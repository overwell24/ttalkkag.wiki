## API 공식문서
[youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/)

## 의존성 패키지 설치
```bash
pip install youtube-transcript-api
```

## 테스트 코드
```python
from youtube_transcript_api import YouTubeTranscriptApi

video_id = ""
script = YouTubeTranscriptApi.get_transcript(video_id, languages=['ko', 'en'])
print(script)
```

## 유튜브 자막 텍스트 변환 코드
```python 
from youtube_transcript_api import YouTubeTranscriptApi
from youtube_transcript_api.formatters import TextFormatter
from urllib.parse import urlparse, parse_qs

# 'v' 파라미터의 값을 추출 함수
from youtube_transcript_api import YouTubeTranscriptApi
from youtube_transcript_api.formatters import TextFormatter
from urllib.parse import urlparse, parse_qs

# 'v' 파라미터 추출 함수
def extract_video_id(url):
    return parse_qs(urlparse(url).query).get('v', [None])[0]

# 동영상 URL 입력
video_url = "https://www.youtube.com/watch?v=1mR2O3fHEWY"
video_id = extract_video_id(video_url)

# 자막을 가져오기 (한국어 우선)
transcript = YouTubeTranscriptApi.get_transcript(video_id, languages=['ko'])

# 자막을 텍스트 형식으로 변환
text_formatter = TextFormatter()
subtitle_text = text_formatter.format_transcript(transcript).replace("\n", " ")

# 자막 출력
print(subtitle_text)
```