# HLTV – Counter-Strike 2 eSport Data and Tournament Platform

## 1. Информация за автора

- **Име:** Стоян Стоянов
- **Факултетен номер:** 2401321037
- **Тема:** HLTV

## 2. Описание на проекта

Проектът представлява модел на релационна база данни,
базиран на онлайн платформата HLTV за Counter-Strike 2.

Основната цел е съхранение, управление и анализ на
информация за играчи, треньори, отбори, турнири,
мачове, класирания и статистики.

## 3. Използвани технологии

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- T-SQL
- draw.io
- Microsoft Power BI
- GitHub

## 4. Съдържание на проекта

- **Концептуален модел – Chen's Database Notation.**[Линк](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=ChenDiagram.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1Ool182qqIRlYEuwt-E-eoiuQDXr_uSlE%26export%3Ddownload)

  ![Снимка](Screenshot%202026-11-29%20142928.png)

- **Логически модел – Crow's Foot Database Notation.**[Линк](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=CrowFoot.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1sxd1iBBpdWna7XOXmJ81Z2oih_sYIeTz%26export%3Ddownload)

  ![Снимка](Screenshot%202026-11-29%20142941.png)

- **Релационна база данни с примерни данни.**[Линк](HLTV.sql)

- **Съхранена процедура (Stored Procedure).**

```sql
CREATE PROCEDURE dbo.sp_RecordMatchMapResult
    @MatchID INT,
    @MapID INT,
    @MapWinnerID INT,
    @NewMatchScore VARCHAR(30),
    @IsMatchFinished BIT = 0
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        IF NOT EXISTS (
            SELECT 1
            FROM [Match]
            WHERE MatchID = @MatchID
              AND (@MapWinnerID = Team1_ID OR @MapWinnerID = Team2_ID)
        )
        BEGIN
            RAISERROR('Невалиден MatchID или MapWinnerID не участва в този мач.', 16, 1);
            RETURN;
        END

        IF EXISTS (
            SELECT 1
            FROM MatchMap
            WHERE MatchID = @MatchID AND MapID = @MapID
        )
        BEGIN
            UPDATE MatchMap
            SET MapWinnerID = @MapWinnerID
            WHERE MatchID = @MatchID AND MapID = @MapID;
        END
        ELSE
        BEGIN
            INSERT INTO MatchMap (MatchID, MapID, MapWinnerID)
            VALUES (@MatchID, @MapID, @MapWinnerID);
        END

        UPDATE [Match]
        SET
            Score = @NewMatchScore,
            Status = CASE
                        WHEN @IsMatchFinished = 1 THEN 'Finished'
                        ELSE 'Live'
                     END
        WHERE MatchID = @MatchID;

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        DECLARE @ErrMsg NVARCHAR(4000) = ERROR_MESSAGE();
        RAISERROR(@ErrMsg, 16, 1);
    END CATCH
END;
GO
```

- **Функция (Function).**

```sql
CREATE FUNCTION dbo.fn_GetPlayerKDRatio (@PlayerID INT)
RETURNS DECIMAL(5, 2)
AS
BEGIN
    DECLARE @TotalKills INT;
    DECLARE @TotalDeaths INT;
    DECLARE @KDRatio DECIMAL(5, 2);

    SELECT
        @TotalKills = SUM(Kills),
        @TotalDeaths = SUM(Deaths)
    FROM Statistic
    WHERE PlayerID = @PlayerID;

    IF @TotalKills IS NULL
        SET @KDRatio = 0.00;
    ELSE IF @TotalDeaths IS NULL OR @TotalDeaths = 0
        SET @KDRatio = CAST(@TotalKills AS DECIMAL(5, 2));
    ELSE
        SET @KDRatio = CAST(@TotalKills AS DECIMAL(10, 2)) / @TotalDeaths;

    RETURN @KDRatio;
END;
GO
```

- **Тригер (Trigger).**

```sql
CREATE TRIGGER trg_AddVRSPointsOnTournamentComplete
ON Tournament
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    IF UPDATE(Status)
    BEGIN
        UPDATE wr
        SET
            wr.VRS_Points = ISNULL(wr.VRS_Points, 0) + i.VRS_Points,
            wr.Points = ISNULL(wr.Points, 0) + i.VRS_Points
        FROM WorldRanking wr
        INNER JOIN Team t ON wr.WorldRankingID = t.WorldRankingID
        INNER JOIN TeamTournament tt ON t.TeamID = tt.TeamID
        INNER JOIN inserted i ON tt.TournamentID = i.TournamentID
        INNER JOIN deleted d ON i.TournamentID = d.TournamentID
        WHERE i.Status = 'Completed'
          AND ISNULL(d.Status, '') <> 'Completed';
    END
END;
GO
```

- **Data Warehouse модел – UML Database Notation.**[Data Warehouse](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=HLTV_Data_Warehouse.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1jdXWVYsocwte7-OR-GFl5vAizvoXj-TI%26export%3Ddownload)

  ![Снимка](Screenshot%202026-11-29%20142957.png)

- **Power BI доклад с аналитични визуализации.**
- ![Снимка](Измерване_1.png)
- ![Снимка](Измерване_2.png)
- ![Снимка](Измерване_3.png)
- ![Снимка](Измерване_4.png)

## 5. Инструкции за инсталация и стартиране

1. Изтеглете проекта от GitHub.
2. Стартирайте SQL Server Management Studio.
3. Отворете и изпълнете предоставения SQL скрипт.
4. Отворете Power BI файла (.pbix).
5. Настройте връзката към локалната SQL Server инстанция.
6. Натиснете Refresh, за да заредите данните.

## 6. Източници

- [HLTV](https://www.hltv.org/)
- [Microsoft SQL Server](https://learn.microsoft.com/en-us/sql/)
- [Microsoft Power BI](https://learn.microsoft.com/en-us/power-bi/)

---

*Проектът е разработен с образователна цел.*
