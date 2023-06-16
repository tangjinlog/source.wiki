# ERROR
DeprecationWarning: 'onAfterSetupMiddleware' option is deprecated #12035

병합 후 로컬에서 yarn start를 해보니 이상한 에러가 발생하면서 실행안됨<br>
심지어 같은 파일인데 창민님은 에러 메세지가 다름<br>
검색해보니 많은 사람들이 고통받고있음<br>
<img width="250px" alt="image" src="https://github.com/tangjinlog/source/assets/96574345/8dbd9173-55b4-4df5-aef5-1f825ad2b413">

충돌나는 부분을 보니 **yarn.lock**에서 발생하는 것 같다.<br>
짐작가는 부분은 merge시에 yarn.lock에 충돌이 엄청많았는데 분량압박으로 그냥 넘겼었음.<br>

<img width="250px" alt="image" src="https://github.com/tangjinlog/source/assets/96574345/16c9810c-2382-4803-8bf0-4841a333c9e4">
<br />

10675줄을 다 볼 자신이없으므로 수동 수정 포기.

### 해결
yarn create react-app . --template typescript로 새로 템플릿을 만들어서<br>
거기에 있는 **순정 yarn.lock**을 프로젝트 폴더에 복붙.<br>
그리고 다시 yarn install
다행히 잘 된다.