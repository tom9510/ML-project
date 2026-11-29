colab에 접속한다. 

상단 메뉴에서 파일 → 노트 열기를 선택한다.

GitHub 탭을 선택한다.

저장소 주소를 입력한다 
https://github.com/tom9510/ML-project

실행할 파일을 선택한다.

GitHub에 있는 데이터파일을 불러온다

base_url = "https://raw.githubusercontent.com/tom9510/ML-project/main/"

train_na = pd.read_csv(base_url + "train_na.csv")

test_x = pd.read_csv(base_url + "test_x.csv")

test_y = pd.read_csv(base_url + "test_y.csv")

를 이용한다.

이후 모두 실행한다.
