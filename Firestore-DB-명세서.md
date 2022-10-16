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
    <td rowspan="8"> users </td>
  </tr>
  <tr>
    <td> minorStatus </td>
    <td> boolean </td>
    <td> FALSE </td>
    <td> 부전공 상태 </td>
    <td> 일반 인증 사용자 전용</td>
    <td rowspan="7"> 사용자 프로필 </td>
    <td rowspan="7"> 사용중 </td>
  </tr>
  <tr>
    <td> doubleMajor-Status </td>
    <td> boolean </td>
    <td> FALSE </td>
    <td> 복수전공 상태 </td>
    <td>일반 인증 사용자 전용</td>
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
    <td> </td>
    <td> </td>
    <td></td>
    <td> </td>
    <td></td>
    <td rowspan="12"> 일반 인증 졸업이수조건 </td>
    <td rowspan="12"> 사용중 </td>
  </tr>
  <tr>
    <td> chapel </td>
    <td> int </td>
    <td></td>
    <td> 채플이수 횟수 </td>
    <td></td>
  </tr>
  <tr>
    <td> electiveMust </td>
    <td> int </td>
    <td></td>
    <td> 교양 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> electiveChoice </td>
    <td> int </td>
    <td></td>
    <td> 교양 선택 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorMust </td>
    <td> int </td>
    <td></td>
    <td> 전공 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorChoice </td>
    <td> int </td>
    <td></td>
    <td> 전공 선택 </td>
  </tr>
  <tr>
    <td> deepMajor </td>
    <td> int </td>
    <td></td>
    <td> 전공 심화 </td>
  </tr>
  <tr>
    <td> minorMajor </td>
    <td> int </td>
    <td></td>
    <td> 부 전공 </td>
  </tr>
  <tr>
    <td> doubleMajor </td>
    <td> int </td>
    <td></td>
    <td> 복수 전공 </td>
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
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td rowspan="12"> 공학 인증 졸업이수조건 </td>
    <td rowspan="12"> 사용중 </td>
  </tr>
  <tr>
    <td> chapel </td>
    <td> int </td>
    <td></td>
    <td> 채플이수 횟수 </td>
    <td></td>
  </tr>
  <tr>
    <td> completionSystem </td>
    <td> mapping </td>
    <td> NULL </td>
    <td> 최저이수학점표 및 이수체계도 </td>
    <td></td>
  </tr>
  <tr>
    <td> electiveMust </td>
    <td> int </td>
    <td></td>
    <td> 교양 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> electiveChoice </td>
    <td> int </td>
    <td></td>
    <td> 교양 선택 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorMust </td>
    <td> int </td>
    <td></td>
    <td> 전공 필수 </td>
    <td></td>
  </tr>
  <tr>
    <td> majorChoice </td>
    <td> int </td>
    <td></td>
    <td> 전공 선택 </td>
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