[CO_Pro_v6.3_사용매뉴얼.html](https://github.com/user-attachments/files/36578911/CO_Pro_v6.3_.html)
<!DOCTYPE html><html lang="ko"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>CO Pro v6.3.0 매뉴얼</title><link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css"><style>:root{--bg:#0b1120;--panel:#131c2e;--panel-2:#0f1626;--border:#263450;--text:#eef2f8;--muted:#8a9ab5}*{box-sizing:border-box;margin:0;padding:0}body{font-family:'Pretendard Variable',Pretendard,'Malgun Gothic',sans-serif;background:var(--bg);color:var(--text);display:flex;min-height:100vh;line-height:1.65}aside{width:250px;background:var(--panel-2);border-right:1px solid var(--border);padding:22px 14px;position:sticky;top:0;height:100vh;overflow-y:auto;display:flex;flex-direction:column;gap:6px}aside b{color:#7dd3fc;margin-bottom:8px}aside input{background:var(--panel);border:1px solid var(--border);color:#fff;padding:8px;border-radius:8px;margin-bottom:8px}aside a{color:#c4d0e3;text-decoration:none;font-size:13px;padding:6px 9px;border-radius:6px}aside a:hover{background:#1b2742}main{flex:1;padding:30px 36px 60px;max-width:920px;margin:0 auto;display:flex;flex-direction:column;gap:16px}.msec{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:18px 20px;display:flex;flex-direction:column;gap:8px}.msec h4{color:#7dd3fc;font-size:17px;border-bottom:1px solid var(--border);padding-bottom:6px}.msec p,.msec li,.msec td,.msec th{font-size:14px}.msec ol,.msec ul{padding-left:22px}code{background:rgba(148,163,184,.15);padding:1px 6px;border-radius:5px}.mtbl{width:100%;border-collapse:collapse}.mtbl th,.mtbl td{border:1px solid var(--border);padding:7px 10px;text-align:left;vertical-align:top}.mtbl th{background:#1b2742;color:#93c5fd}@media(max-width:760px){body{flex-direction:column}aside{width:100%;height:auto;position:static}}@media print{body{background:#fff;color:#000}aside{display:none}.msec{background:#fff;border-color:#ccc;break-inside:auto}.msec h4{color:#1e3a8a}.mtbl th{background:#eef3fb;color:#1e3a8a}.mtbl th,.mtbl td{border-color:#cbd5e1;color:#111}code{background:#f1f5f9;color:#111}main{padding:0;max-width:none}}</style></head><body><aside><b>📖 CO Pro v6.3.0 매뉴얼</b><input id="s" placeholder="검색" oninput="var q=this.value.toLowerCase();document.querySelectorAll('.msec').forEach(function(c){c.style.display=(!q||c.innerText.toLowerCase().indexOf(q)>-1)?'flex':'none'})">
        <a href="#m0">0. 새로 바뀐 점 (v6.3)</a>
        <a href="#m1">1. 빠른 시작 (3분)</a>
        <a href="#m2">2. 명령어로 만들기</a>
        <a href="#m3">3. 결과 보기 (앱 안에서)</a>
        <a href="#m4">4. 고치기 ① 명령·음성</a>
        <a href="#m5">5. 고치기 ② 화면 눌러서</a>
        <a href="#m6">6. 슬라이드별 수정</a>
        <a href="#m7">7. 말로 새 문서 만들기</a>
        <a href="#m8">8. 수정 전후 비교·변경 내역서</a>
        <a href="#m9">9. 문서 불러오기</a>
        <a href="#m10">10. 파일로 저장 (형식별)</a>
        <a href="#m11">11. 협업·노트 도구</a>
        <a href="#m12">12. 결재선·서명·직인</a>
        <a href="#m13">13. AI 정리·분석</a>
        <a href="#m14">14. 정리함·책자·일괄 PPT</a>
        <a href="#m15">15. 보안·백업</a>
        <a href="#m16">16. GitHub Pages 배포</a>
        <a href="#m17">17. 단축키·문제 해결</a>
      <a href="#" onclick="window.print();return false;">🖨️ 인쇄 / PDF</a></aside><main>
        <div class="msec" id="m0" style="display: flex;"><h4>0. 새로 바뀐 점</h4>
          <table class="mtbl"><tbody><tr><th>버전</th><th>바뀐 내용</th></tr>
            <tr><td><b>v6.3</b></td><td>① 결과 화면의 글자·칸을 <b>눌러서 바로 고치기</b> ② <b>슬라이드별 수정</b>(“3번 슬라이드 제목을 ○○로”, 숨기기, 발표자 노트) ③ <b>말로 새 문서 만들기</b>(🎙) ④ 판 비교 결과를 <b>변경 내역서</b>(PDF·Word·인쇄)로 저장 ⑤ 매뉴얼 전면 개정</td></tr>
            <tr><td>v6.2</td><td>외부 프로그램 없이 <b>앱 안 결과 보기</b>(원본·문서·슬라이드·시트), <b>🎤 음성 수정</b>, <b>수정 전후 비교</b>와 판 되돌리기</td></tr>
            <tr><td>v6.1</td><td>PowerPoint·Word·Excel <b>‘손상/복구’ 경고 해결</b>, <b>명령어로 같은 문서 반복 수정</b>, 수정판 번호(_v2, _v3) 관리</td></tr>
            <tr><td>v6.0</td><td>전면 재작성: 진짜 Word/Excel/PPT 파일, 한글(HWP·HWPX) 읽기, 결재선·서명, 협업 도구 붙여넣기, 정리함·책자</td></tr>
          </tbody></table>
        </div>
        <div class="msec" id="m1" style="display: flex;"><h4>1. 빠른 시작 (3분)</h4>
          <ol>
            <li><b>Chrome 또는 Edge</b>로 CO Pro 파일(또는 GitHub Pages 주소)을 엽니다. 처음 한 번은 인터넷이 필요합니다.</li>
            <li>위쪽 <b>업무 양식</b>에서 <code>🧾 견적서</code>를 누릅니다 → 표 편집기와 아래 <b>👁 결과 보기</b>에 A4 견적서가 바로 나타납니다.</li>
            <li>결과 화면의 숫자를 <b>눌러서</b> 고치거나, <code>🎤 말하기</code>를 누르고 “2행 수량을 5로 바꿔줘”라고 말합니다. 바뀐 칸은 노란색으로 표시됩니다.</li>
            <li>탭을 <b>슬라이드</b>·<b>시트</b>로 바꿔 PowerPoint·Excel 모양으로 확인합니다.</li>
            <li>파일이 필요하면 <code>💾 파일로 저장</code> → <code>만들기</code>.</li>
          </ol>
          <p>✅ 확인: 내려받은 파일을 열었을 때 ‘복구’ 경고 없이 표·합계·결재란이 그대로면 정상입니다.</p>
        </div>
        <div class="msec" id="m2" style="display: flex;"><h4>2. 명령어로 만들기</h4>
          <p>명령창에 <b>[양식] + [형식]</b>을 자연스럽게 적고 <code>Ctrl+Enter</code> 또는 <code>명령 실행</code>. 결과는 앱 안에 먼저 보이고, “저장/다운로드/파일로/바로”를 넣으면 곧장 파일로 받습니다.</p>
          <table class="mtbl"><tbody><tr><th>이렇게 쓰면</th><th>이렇게 동작</th></tr>
            <tr><td>견적서 파워포인트로 만들어줘</td><td>견적서 → 슬라이드 탭에 표시</td></tr>
            <tr><td>거래명세서 엑셀로 저장해줘</td><td>거래명세서 → Excel 파일 저장 창</td></tr>
            <tr><td>이 표 워드로 / 한글로 / PDF로</td><td>현재 문서를 해당 형식으로</td></tr>
            <tr><td>단가 10% 인상하고 PPT로 다시 만들어줘</td><td>고친 뒤 그 형식으로 다시</td></tr>
            <tr><td>다시 만들어줘</td><td>마지막으로 만든 형식으로 다시</td></tr>
            <tr><td>노션용으로 복사해줘</td><td>서식 있는 표를 클립보드에 복사</td></tr>
            <tr><td>분석해줘 / 개인정보 가려줘 / 매뉴얼</td><td>분석 창 / 개인정보 가리기 / 이 매뉴얼</td></tr>
          </tbody></table>
          <p>지금 작업 중인 문서와 같은 종류를 부르면(예: 견적서 작업 중 “견적서 엑셀로”) 고친 내용이 그대로 유지됩니다. 새 양식이 필요하면 “새로”를 넣으세요.</p>
        </div>
        <div class="msec" id="m3" style="display: flex;"><h4>3. 결과 보기 — 외부 프로그램 없이 앱 안에서</h4>
          <table class="mtbl"><tbody><tr><th>탭</th><th>보이는 것</th></tr>
            <tr><td>원본</td><td>불러온 이미지·PDF 원래 모습 (글자인식 결과와 비교)</td></tr>
            <tr><td>문서</td><td>Word·한글·PDF로 저장될 A4 문서. 빨간 가는 선 = 쪽이 나뉘는 위치</td></tr>
            <tr><td>슬라이드</td><td>PowerPoint로 저장될 슬라이드 전체(번호·노트 📝 표시)</td></tr>
            <tr><td>시트</td><td>Excel로 저장될 시트. 합계 칸을 누르면 위쪽 fx 줄에 <code>=SUM(…)</code> 수식 표시</td></tr>
          </tbody></table>
          <ul>
            <li><code>－ / ＋</code> 확대·축소, <code>⛶ 크게</code> 전체 화면(Esc 또는 ✕ 작게로 복귀).</li>
            <li><b>바뀐 곳 표시</b>: 방금 수정된 칸은 노란색, 새 행은 초록색. 칸에 마우스를 올리면 이전 값이 보입니다.</li>
            <li>버튼을 누르면 예전처럼 바로 파일로 받고 싶다면 ‘문서 만들기’ 오른쪽 <b>바로 파일로 받기</b>를 켭니다.</li>
          </ul>
        </div>
        <div class="msec" id="m4" style="display: flex;"><h4>4. 고치기 ① 명령·음성</h4>
          <p>결과 보기 위 입력칸, 표 위 <code>✏️ 명령으로 수정</code>, 또는 명령창에 씁니다. 여러 개는 줄바꿈이나 “~하고”로 잇습니다. 음성은 <code>🎤 말하기</code>(단축키 <b>Alt+V</b>)를 누르고 그대로 말하면 됩니다.</p>
          <table class="mtbl"><tbody><tr><th>쓰거나 말하기</th><th>동작</th></tr>
            <tr><td>2행 수량을 5로 / 토너의 단가를 70,000으로</td><td>칸 값 바꾸기 (행 번호 또는 항목 이름)</td></tr>
            <tr><td>행 추가 품목 노트북 수량 2 단가 120만</td><td>행 추가 (‘120만’·‘1.2억’ 인식)</td></tr>
            <tr><td>3행 삭제 / 토너 행 삭제</td><td>행 삭제</td></tr>
            <tr><td>단가 10% 인상 / 2행 단가 5% 할인</td><td>비율 조정 (공급가액·부가세 자동 재계산)</td></tr>
            <tr><td>비고 열 삭제 / 담당 열 추가 / 수량 열 이름을 개수로</td><td>열 편집</td></tr>
            <tr><td>금액 내림차순 정렬 / 토너를 잉크로 모두 바꿔</td><td>정렬 / 일괄 바꾸기</td></tr>
            <tr><td>제목을 ○○로 / 고객사를 ㈜한빛으로 / 결재선을 담당, 과장, 부장으로</td><td>문서 정보</td></tr>
            <tr><td>차트는 원형으로 / 테마를 에메랄드로 / 서식을 공문서형으로</td><td>모양 바꾸기</td></tr>
            <tr><td>되돌려</td><td>방금 수정 취소 (Ctrl+Z)</td></tr>
          </tbody></table>
          <p>🎤 말할 때는 “<b>이 행</b> 수량을 <b>오로</b>”, “<b>두 대</b>”, “<b>십 퍼센트</b>”, “<b>삼십오만 원</b>”처럼 말해도 숫자로 알아듣습니다. ‘말하면 바로 적용’을 끄면 받아 적은 글을 확인한 뒤 <code>적용</code>을 누릅니다. 알아듣지 못하면 예시가 표시되고, AI 키가 있으면 <code>🤖 AI로</code>가 자유로운 문장을 처리합니다.</p>
        </div>
        <div class="msec" id="m5" style="display: flex;"><h4>5. 고치기 ② 결과 화면을 눌러서 바로</h4>
          <ol>
            <li>결과 보기 위쪽 <b>눌러서 고치기</b>가 켜져 있는지 확인합니다(기본 켜짐). 고칠 수 있는 곳에 마우스를 올리면 파란 점선이 나타납니다.</li>
            <li>문서·슬라이드·시트의 <b>표 칸, 열 이름, 문서 제목, 슬라이드 제목·부제목</b>을 누르고 새 값을 입력합니다.</li>
            <li><b>Enter</b> = 저장, <b>Esc</b> = 취소, 다른 곳을 누르면 저장됩니다.</li>
          </ol>
          <p>수량·단가를 고치면 공급가액·부가세·합계가 자동으로 다시 계산됩니다. 합계(수식) 칸은 계산 결과라 직접 고칠 수 없습니다. 고친 내용은 표 편집기와 모든 탭에 같이 반영되고, 판으로 기록됩니다.</p>
        </div>
        <div class="msec" id="m6" style="display: flex;"><h4>6. 슬라이드별 수정</h4>
          <p>슬라이드 탭 왼쪽 위의 번호(1, 2, 3…)를 보고 말하거나 씁니다. 슬라이드 제목은 화면에서 눌러 바로 고칠 수도 있습니다.</p>
          <table class="mtbl"><tbody><tr><th>쓰거나 말하기</th><th>동작</th></tr>
            <tr><td>3번 슬라이드 제목을 장비 상세 내역으로 바꿔</td><td>그 슬라이드 제목만 변경</td></tr>
            <tr><td>2번 슬라이드 부제목을 VAT 포함 기준으로</td><td>부제목 변경</td></tr>
            <tr><td>표지 슬라이드 제목을 2027 사업계획으로</td><td>표지 제목 변경 (표지·요약·차트·인사이트·마지막 슬라이드로도 지정 가능)</td></tr>
            <tr><td>마지막 슬라이드 숨겨 / 4번 슬라이드 빼줘</td><td>슬라이드 숨기기 (PPT 파일에서도 빠짐)</td></tr>
            <tr><td>모든 슬라이드 보이게</td><td>숨긴 슬라이드 다시 표시</td></tr>
            <tr><td>3번 슬라이드 노트에 핵심 금액 강조 넣어</td><td>발표자 노트 입력 (번호 옆 📝 표시)</td></tr>
            <tr><td>슬라이드 원래대로</td><td>슬라이드별 수정 모두 초기화</td></tr>
          </tbody></table>
          <p>슬라이드별 수정은 문서마다 따로 기억되며, <code>💾 파일로 저장 → PowerPoint</code>로 받은 .pptx에 그대로 들어갑니다.</p>
        </div>
        <div class="msec" id="m7" style="display: flex;"><h4>7. 말(또는 글)로 새 문서 만들기</h4>
          <ol>
            <li>명령창 아래 <code>🎙 말로 새 문서</code>를 누릅니다(마이크 허용).</li>
            <li>양식 이름과 내용을 쉼표 끊듯 말합니다: “<b>견적서 만들어줘. 고객사 한빛전자, 노트북 두 대 백이십만 원, 모니터 세 대 삼십오만 원, 설치비 1식 이십만 원</b>”.</li>
            <li>다 말했으면 버튼을 <b>한 번 더</b> 누릅니다 → 표와 결과 화면이 바로 만들어집니다.</li>
          </ol>
          <ul>
            <li>주간보고: “주간업무보고 작성해줘, 기획 화면 설계 확정 김민수 80% 진행, 개발 결제 연동 이지은 60% 지연”.</li>
            <li>같은 문장을 명령창에 <b>글로 써도</b> 똑같이 만들어집니다.</li>
            <li>틀린 부분은 4·5장 방법(말·화면 누르기)으로 바로 고칩니다.</li>
          </ul>
        </div>
        <div class="msec" id="m8" style="display: flex;"><h4>8. 수정 전후 비교 · 변경 내역서</h4>
          <ol>
            <li><code>🔍 수정 전후 비교</code> → ‘이전’·‘이후’ 판을 고릅니다(고칠 때마다 판 자동 저장, 문서당 최근 30판).</li>
            <li>노랑 = 바뀐 칸(빨간 줄 = 이전 값), 초록 = 추가 행, 빨간 줄 = 삭제 행·열.</li>
            <li><b>📄 변경 내역서</b>: <code>👁 보기</code> · <code>PDF 저장</code> · <code>Word 저장</code> · <code>인쇄</code>. 결재란, 비교 범위, 수정 경과, <b>합계금액 증감</b>, 상세 변경표가 들어갑니다.</li>
            <li><code>↶ ‘이전’ 판으로 되돌리기</code>로 예전 상태로 돌아갈 수 있습니다(지금 상태도 판으로 남음).</li>
          </ol>
        </div>
        <div class="msec" id="m9" style="display: flex;"><h4>9. 문서 불러오기</h4>
          <table class="mtbl"><tbody><tr><th>종류</th><th>지원 형식</th><th>방법</th></tr>
            <tr><td>워드프로세서</td><td>Word(.docx), 한글(.hwp, .hwpx), .odt, RTF</td><td><code>📄 문서 열기</code> 또는 끌어다 놓기</td></tr>
            <tr><td>스프레드시트</td><td>.xlsx .xlsm .xls .csv .tsv .ods .numbers</td><td>시트가 여러 개면 선택 창</td></tr>
            <tr><td>프레젠테이션</td><td>.pptx .odp</td><td>슬라이드의 표·본문 추출 → 슬라이드 탭</td></tr>
            <tr><td>PDF</td><td>글자가 있는 PDF</td><td>원본 탭에 원래 PDF 표시</td></tr>
            <tr><td>이미지</td><td>JPG PNG WEBP, 화면 캡처, 카메라</td><td>글자인식 후 원본 탭과 비교</td></tr>
            <tr><td>협업·노트</td><td>Notion/Obsidian 내보내기, 구글 문서·시트 공유 링크</td><td>파일 열기 또는 주소 → <code>가져오기</code></td></tr>
            <tr><td>복사한 표</td><td>엑셀·구글시트·노션·웹 표</td><td>명령창에 <b>Ctrl+V</b></td></tr>
          </tbody></table>
          <p>옛 형식(.doc, .ppt)은 해당 프로그램에서 .docx/.pptx로 다시 저장 후 여세요. 배포용(보호) 한글 문서는 미리보기 글만 읽힙니다.</p>
        </div>
        <div class="msec" id="m10" style="display: flex;"><h4>10. 파일로 저장 (형식별)</h4>
          <table class="mtbl"><tbody><tr><th>형식</th><th>결과</th><th>확인 방법</th></tr>
            <tr><td>Word</td><td>.docx (표·결재란·서명·직인)</td><td>Word/한글/Google 문서에서 열기</td></tr>
            <tr><td>한글용</td><td>한글 2010 이상에서 바로 열리는 .docx</td><td>한글에서 열고 [다른 이름으로 저장 → HWP/HWPX]</td></tr>
            <tr><td>Excel</td><td>머리글 색·천단위·합계 수식·틀고정·필터·A4 인쇄 설정</td><td>합계 칸을 눌러 수식이 보이면 정상</td></tr>
            <tr><td>PowerPoint</td><td>표지·요약·표·편집 가능한 차트·인사이트, 슬라이드별 수정 반영</td><td>차트 더블클릭 → 데이터 편집 가능</td></tr>
            <tr><td>PDF / 인쇄</td><td>A4 PDF(행이 잘리지 않게 쪽 나눔) / 글자 선택되는 인쇄 PDF</td><td>인쇄 창 대상: ‘PDF로 저장’</td></tr>
          </tbody></table>
          <p>같은 문서를 다시 저장하면 파일 이름 끝에 <code>_v2</code>, <code>_v3</code>가 붙고 정리함에 ‘수정 N판’으로 갱신됩니다. 모든 Office 파일은 저장 직전에 보이지 않는 깨진 문자를 지우고 규격을 점검합니다(‘복구’ 경고 방지).</p>
        </div>
        <div class="msec" id="m11" style="display: flex;"><h4>11. 협업·노트 도구 (Notion · Google · OneNote · Obsidian · Slack)</h4>
          <ol>
            <li><code>표 복사(서식)</code> → Notion·Google 문서·OneNote·Slack·메일에 <b>Ctrl+V</b>. Google 시트·Excel에 붙이면 칸이 나뉩니다.</li>
            <li><code>Markdown 복사</code> → Notion·Obsidian에 붙이면 표가 됩니다.</li>
            <li><code>파일로…</code> → Notion 데이터베이스용 CSV, Markdown, JSON, HTML.</li>
          </ol>
          <p>※ 브라우저 보안상 Notion·Google 계정에 직접 저장하지는 않습니다.</p>
        </div>
        <div class="msec" id="m12" style="display: flex;"><h4>12. 결재선·서명·직인</h4>
          <ol>
            <li>결과 보기의 <code>⚙️ 서식·결재란</code>(또는 Word·PDF 저장 창)에서 결재선 직책을 입력합니다.</li>
            <li>각 칸의 <code>✍️ 서명</code>(마우스·터치), <code>🖼️ 도장</code>(이미지), <code>🏷️ 상태</code>(전결·대결·후결 등).</li>
            <li>자주 쓰는 서명은 <b>개인 서명함</b>에 저장.</li>
            <li>배치: <b>기업형</b>(결재란 오른쪽 위) / <b>공문서형</b>(두문·본문·결문, 결재란 아래).</li>
            <li><code>👁 미리보기에만 적용</code>을 누르면 파일을 받지 않고 화면에만 반영됩니다.</li>
          </ol>
        </div>
        <div class="msec" id="m13" style="display: flex;"><h4>13. AI 정리·분석</h4>
          <ul>
            <li><b>AI 표 정리</b>: 긴 회의록·메모를 표로. Gemini 또는 OpenAI API 키 필요. 키 없이도 <code>🧩 입력 글 → 표</code>는 동작.</li>
            <li><b>AI 분석</b>: 키가 있으면 AI, 없으면 <code>⚡ 무료 통계 분석</code>이 요약과 차트·테마를 추천.</li>
            <li>분석 결과는 PPT 요약·인사이트 슬라이드와 문서 ‘검토 의견’에 자동으로 들어갑니다.</li>
          </ul>
          <p>⚠️ API 키는 이 브라우저에만 저장됩니다. 공용 PC에서는 ‘키 저장’을 끄세요. AI 결과는 반드시 사람이 확인하세요.</p>
        </div>
        <div class="msec" id="m14" style="display: flex;"><h4>14. 정리함 · PDF 합본 책자 · 일괄 PPT</h4>
          <ol>
            <li>만든 문서는 정리함에 자동 기록(같은 문서는 ‘수정 N판’으로 갱신).</li>
            <li>여러 파일을 한 번에 올리거나, 문서를 체크해 <b>PDF 합본 책자</b>(표지·목차), <b>일괄 PPT</b>, <b>ZIP</b>, <b>통합 엑셀</b>, <b>1개 표 병합</b>.</li>
            <li>정리함의 <code>열기</code>로 다시 열면 같은 문서로 이어서 고칠 수 있습니다.</li>
          </ol>
        </div>
        <div class="msec" id="m15" style="display: flex;"><h4>15. 보안 · 백업</h4>
          <ul>
            <li><b>워터마크</b>, <b>PIN 잠금</b>(화면 가림용), <b>공용 PC 모드</b>(창 닫으면 작업 삭제), <b>개인정보 가리기</b>.</li>
            <li><b>통합 백업</b>: 설정·히스토리·정리함·서명함을 JSON 하나로 저장/복원 → 다른 PC로 이동.</li>
          </ul>
        </div>
        <div class="msec" id="m16" style="display: flex;"><h4>16. GitHub Pages 배포 (앱처럼 설치)</h4>
          <ol>
            <li><code>📦 배포·백업</code> → <code>배포 패키지(ZIP)</code> 받기 → 압축 풀기.</li>
            <li>github.com → <b>+ → New repository</b> → 이름(예: co-pro) → Public → Create.</li>
            <li><b>uploading an existing file</b> → 압축 푼 파일 모두 끌어다 놓기 → Commit changes.</li>
            <li><b>Settings → Pages</b> → Branch: <code>main</code> / <code>/(root)</code> → Save.</li>
            <li>1~2분 뒤 <code>https://아이디.github.io/co-pro/</code> 접속 → <code>📲 앱 설치</code>.</li>
          </ol>
          <p>💡 https 주소로 쓰면 마이크 허용을 한 번만 하면 되고, 설치형 앱·오프라인 캐시가 동작합니다. 새 버전은 같은 저장소에 파일을 덮어 올리면 됩니다.</p>
        </div>
        <div class="msec" id="m17" style="display: flex;"><h4>17. 단축키 · 문제 해결</h4>
          <table class="mtbl"><tbody><tr><th>단축키</th><th>기능</th></tr>
            <tr><td>Ctrl+Enter</td><td>명령 실행</td></tr><tr><td>Alt+V</td><td>음성 명령 시작/멈춤</td></tr>
            <tr><td>Ctrl+V (명령창)</td><td>표/이미지 붙여넣기 → 자동 변환</td></tr>
            <tr><td>Ctrl+Z / Ctrl+Y</td><td>되돌리기 / 다시</td></tr><tr><td>Enter / Esc (화면 수정 중)</td><td>저장 / 취소</td></tr><tr><td>Esc</td><td>열린 창 닫기</td></tr></tbody></table>
          <ul>
            <li><b>마이크가 안 됨</b> → Chrome·Edge 사용, 주소창 왼쪽 자물쇠(ⓘ) → 마이크 ‘허용’, 인터넷 연결 확인(음성 인식은 브라우저 회사 서버 사용).</li>
            <li><b>말을 잘못 알아들음</b> → 또박또박, “○행 ○○을 ○○로” 순서로. 받아 적은 글은 입력칸에서 고친 뒤 <code>적용</code>.</li>
            <li><b>Office ‘복구’ 경고</b> → v6.1부터 해결. 이전 버전으로 만든 파일은 다시 저장하세요.</li>
            <li><b>웹문서 가져오기 실패</b> → 페이지의 표를 복사해 명령창에 Ctrl+V.</li>
            <li><b>한글 파일이 안 읽힘</b> → 한글에서 HWPX 또는 PDF로 저장 후 열기.</li>
            <li><b>화면을 눌러도 안 고쳐짐</b> → ‘눌러서 고치기’ 체크 확인. 합계 수식 칸·원본 탭은 고칠 수 없습니다.</li>
          </ul>
        </div>
      </main></body></html>
