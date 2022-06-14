<table>
  <tr>
    <td>일련번호</td>
    <td>테이블명</td>
    <td>필드명</td>
    <td>데이터타입</td>
    <td>기본값</td>
    <td>필드설명</td>
    <td>필드특이사항</td>
    <td>테이블설명</td>
    <td>사용유무</td>
  </tr>
  <tr>
    <td rowspan="8"> 1 </td>
    <td rowspan="8"> Users </td>
  </tr>
  <tr>
    <td> userKey </td>
    <td> varchar </td>
    <td></td>
    <td> 사용자 ID </td>
    <td> 자동 할당 </td>
    <td rowspan="7"> 사용자 프로필 </td>
    <td rowspan="7"> 사용중 </td>
  </tr>
  <tr>
    <td> credits </td>
    <td> mapping </td>
    <td> NULL </td>
    <td> 학점 </td>
    <td></td>
  </tr>
  <tr>
    <td> email </td>
    <td> varchar </td>
    <td></td>
    <td> 이메일 </td>
    <td></td>
  </tr>
  <tr>
    <td> engineeringStatus </td>
    <td> boolean </td>
    <td> TRUE </td>
    <td> 공학인증 여부 </td>
    <td></td>
  </tr>
  <tr>
    <td> grade </td>
    <td> int </td>
    <td></td>
    <td> 학년 </td>
    <td></td>
  </tr>
  <tr>
    <td> status </td>
    <td> boolean </td>
    <td> TRUE </td>
    <td> 학적 상태 </td>
    <td></td>
  </tr>
  <tr>
    <td> studentID </td>
    <td> int </td>
    <td></td>
    <td> 학번 </td>
    <td></td>
  </tr>
</table>

***

<table>
  <tr>
    <td>일련번호</td>
    <td>테이블명</td>
    <td>필드명</td>
    <td>데이터타입</td>
    <td>기본값</td>
    <td>필드설명</td>
    <td>필드특이사항</td>
    <td>테이블설명</td>
    <td>사용유무</td>
  </tr>
  <tr>
    <td rowspan="12"> 2 </td>
    <td rowspan="12"> Credits </td>
  </tr>
  <tr>
    <td> year </td>
    <td> varchar </td>
    <td></td>
    <td> 학년도 </td>
    <td></td>
    <td rowspan="12"> 일반 인증 졸업이수조건 </td>
    <td rowspan="12"> 사용중 </td>
  </tr>
  <tr>
    <td> chapel </td>
    <td> int </td>
    <td></td>
    <td> 채플수강 개수 </td>
    <td></td>
  </tr>
  <tr>
    <td> geA </td>
    <td> int </td>
    <td></td>
    <td> 교양 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> geB </td>
    <td> int </td>
    <td></td>
    <td> 교양 선택 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorA </td>
    <td> int </td>
    <td></td>
    <td> 전공 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorB </td>
    <td> int </td>
    <td></td>
    <td> 교양 선택 </td>
    <td></td>
  </tr>
  <tr>
    <td> total </td>
    <td> int </td>
    <td></td>
    <td> 전체 학점 </td>
    <td></td>
  </tr>
</table>

***

<table>
  <tr>
    <td>일련번호</td>
    <td>테이블명</td>
    <td>필드명</td>
    <td>데이터타입</td>
    <td>기본값</td>
    <td>필드설명</td>
    <td>필드특이사항</td>
    <td>테이블설명</td>
    <td>사용유무</td>
  </tr>
  <tr>
    <td rowspan="12"> 3 </td>
    <td rowspan="12"> EngineeringCredits </td>
  </tr>
  <tr>
    <td> year </td>
    <td> varchar </td>
    <td></td>
    <td> 학년도 </td>
    <td></td>
    <td rowspan="12"> 공학 인증 졸업이수요조건 </td>
    <td rowspan="12"> 사용중 </td>
  </tr>
  <tr>
    <td> chapel </td>
    <td> int </td>
    <td></td>
    <td> 채플수강 개수 </td>
    <td></td>
  </tr>
  <tr>
    <td> completionSystem </td>
    <td> mapping </td>
    <td> NULL </td>
    <td> 최저이수요구표 이미지 및 설명 </td>
    <td></td>
  </tr>
  <tr>
    <td> geA </td>
    <td> int </td>
    <td></td>
    <td> 교양 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> geB </td>
    <td> int </td>
    <td></td>
    <td> 교양 선택 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorA </td>
    <td> int </td>
    <td></td>
    <td> 전공 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorB </td>
    <td> int </td>
    <td></td>
    <td> 교양 선택 </td>
    <td></td>
  </tr>
  <tr>
    <td> total </td>
    <td> int </td>
    <td></td>
    <td> 전체 학점 </td>
    <td></td>
  </tr>
</table>