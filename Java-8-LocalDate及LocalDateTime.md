# 簡述
在Java 8之前，日期與時間的API(java.util.Date)一直存在著幾個問題。以往的Date物件同時包含了日期以及時間(如時、分、秒)的資訊，因此如果只是要使用到日期的資訊，通常還需要將Date物件的時間設定在00:00:00或者是其他固定的時刻，避免在運算時會有一些差異。同樣地，如果只是要使用到時間的資訊，也需要將Date物件的日期設定在固定的日子，這些都讓Date物件在使用變得不太方便。此外，Date物件所使用的年、月數值也十分不直覺，前者是以1900年為基準來增加或是減少的年數，後者則是以0~11來表示1~12月。
## 核心概念
Java 8之後，新增了一組日期和時間相關的API，都包含在「java.time」這個Package內。相較於之前的java.util.Date，java.time所提供的類別與物件，擁有以下幾點特性：

### 物件的值不會被改變：
java.time套件底下的物件都是Immutable Object，設計師只能夠通過一些類別或是物件方法來產生新的不同數值的物件。也因此這些物件都可以同時在不同的執行緒下被使用(thread-safe)。
### 領域驅動設計(Domain-driven design)：
java.time套件將日期與時間依據不同的使用案例，區分成不同的類別，不像以前的java.util.Date是同時結合了時間與日期和時區的大雜燴。
### 支援多種曆法：
java.time套件除了能支援國際通用的ISO 8601日期與時間的表示方式外，還支援一些non-ISO的曆法(如日本常會使用紀年年號)，都放置在java.time.chrono套件內。

## 一些工作上會用到的CODE

### 取得當前時間
_LocalDateTime currentDateTime = LocalDateTime.now();_

_int year = currentDateTime.getYear();_

_int month = currentDateTime.getMonthValue();_

_Month m = currentDateTime.getMonth();_

_int day = currentDateTime.getDayOfMonth();_

_DayOfWeek w = currentDateTime.getDayOfWeek();_

_int hour = currentDateTime.getHour();_

_int minute = currentDateTime.getMinute();_

_int second = currentDateTime.getSecond();_

### 修改日期或時間
可呼叫 WITH OR PLUS開頭的METHOD 進行設定或是加減時間
currentDate.withDayOfMonth(1);
LocalDateTime.now().plusWeeks(1);
LocalDateTime.now().plusDays(7);

###時間點的轉換
_LocalDateTime.now().with(TemporalAdjusters.lastDayOfMonth());_  =>回傳時間為當月最後一天 可以不用特別判斷大月小月是這個方法的優點

**TemporalAdjusters提供了next和nextOrSame與previous和previousOrSame方法，可以快速找出某一時間點往前或是往後距離最近的星期日子。**
_previousWednesdayDateTime = LocalDateTime.now().with(TemporalAdjusters.previousOrSame(DayOfWeek.WEDNESDAY));_

_nextWednesdayDateTime = LocalDateTime.now().with(TemporalAdjusters.next(DayOfWeek.WEDNESDAY));_

###減少時間精確度
在進行時間運算的時候，常常會因為時間的精確度而造成一些誤差。例如在以往使用Date物件做日期計算的時候，都必須特意將時間設為00:00:00或者是其他固定的時刻。在java.time套件下，已有內建減少時間精確度的相關實作，就不必再由設計師自行手動調整了！

_hourDateTime = LocalDateTime.now().truncatedTo(ChronoUnit.HOURS); //捨棄比小時小的單位_





**資料來源 MagicLen**