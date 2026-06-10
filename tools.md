[run.zip](https://github.com/user-attachments/files/28782458/run.zip)

## 최초 등록시

1. 압축 풀고
```bash
chmod +x  *
```

2.tmux 설치
```bash
sudo apt install tmux
``` 

## 실행 방법
```bash
./abc-launch
```

## 리로드 방법
새로 생긴 터미널에서 나온 명령어 실행!
```bash
cd ~/team_abc_ws && colcon build && cd - && ./broadcast abc
```

## 종료 방법
새로 생긴 터미널에서
```bash
./abc-exit
```