
import pandas as pd
from datetime import datetime
from google.colab import files

# ==========================================
# 1. 固定每日五個時段
# ==========================================

time_slots = [
    "08:00-10:00",
    "10:00-12:00",
    "12:00-14:00",
    "14:00-16:00",
    "16:00-18:00"
]

# ==========================================
# 2. 排班者設定條件
# ==========================================

print("========== 排班條件設定 ==========")

# 設定最低出席人數
min_attendees = int(input("請輸入最低出席人數（例如3人）："))

# 是否優先安排假日
holiday_preference = input(
    "是否希望優先安排假日？(y/n)："
).strip().lower()

while holiday_preference not in ["y", "n"]:
    holiday_preference = input(
        "請輸入 y 或 n："
    ).strip().lower()

# 設定假日加權分數
if holiday_preference == "y":
    holiday_weight = float(
        input("請輸入假日加權分數（例如2）：")
    )
else:
    holiday_weight = 0

print("\n設定完成！")
print("最低出席人數：", min_attendees)
print("假日加權分數：", holiday_weight)


# ==========================================
# 3. 匯入 CSV 資料
# ==========================================

print("\n請上傳選手出席資料 CSV")

uploaded = files.upload()
filename = list(uploaded.keys())[0]

df = pd.read_csv(filename, encoding="utf-8-sig")

# 檢查必要欄位
required_columns = ["姓名", "日期", "時段", "可出席"]

for col in required_columns:
    if col not in df.columns:
        raise ValueError(f"缺少必要欄位：{col}")

# 整理日期格式
df["日期"] = pd.to_datetime(
    df["日期"], errors="raise"
).dt.strftime("%Y-%m-%d")

# 整理時段格式
df["時段"] = df["時段"].astype(str).str.strip()

# 檢查時段是否符合固定五個區間
invalid_slots = df[
    ~df["時段"].isin(time_slots)
]

if not invalid_slots.empty:
    raise ValueError(
        "CSV 存在不符合規定的時段：\n"
        + str(invalid_slots["時段"].unique())
    )

# ==========================================
# 4. 整理選手出席狀態
# ==========================================

def convert_attendance(value):

    value = str(value).strip().lower()

    if value in ["是", "yes", "true", "1", "出席"]:
        return True

    elif value in ["否", "no", "false", "0", "缺席"]:
        return False

    else:
        raise ValueError(
            f"無法辨識出席狀態：{value}"
        )


df["可出席"] = df["可出席"].apply(
    convert_attendance
)

# 避免重複計算同一位選手
if df.duplicated(
    subset=["姓名", "日期", "時段"]
).any():

    raise ValueError(
        "發現同一選手在同一日期及時段有重複資料！"
    )


# ==========================================
# 5. 判斷是否為假日
# ==========================================

def is_holiday(date):

    weekday = datetime.strptime(
        date, "%Y-%m-%d"
    ).weekday()

    # 星期六、星期日視為假日
    return weekday >= 5


# ==========================================
# 6. 篩選達到最低出席人數的時段
# ==========================================

candidate_slots = []

grouped = df.groupby(
    ["日期", "時段"]
)

for (date, time_slot), group in grouped:

    # 找出可以出席的選手
    available_players = group[
        group["可出席"] == True
    ]["姓名"].tolist()

    # 計算出席人數
    attendance_count = len(available_players)

    # 判斷是否達到最低出席門檻
    if attendance_count >= min_attendees:

        # 計算假日加權
        holiday_bonus = 0

        if holiday_preference == "y":
            if is_holiday(date):
                holiday_bonus = holiday_weight

        # 計算總分
        total_score = attendance_count + holiday_bonus

        candidate_slots.append({

            "日期": date,

            "星期": [
                "星期一", "星期二", "星期三",
                "星期四", "星期五", "星期六",
                "星期日"
            ][datetime.strptime(
                date, "%Y-%m-%d"
            ).weekday()],

            "時段": time_slot,

            "出席人數": attendance_count,

            "是否假日": (
                "是" if is_holiday(date) else "否"
            ),

            "假日加權": holiday_bonus,

            "總分": total_score,

            "可出席選手": available_players

        })


# ==========================================
# 7. 依照加權分數排序
# ==========================================

if len(candidate_slots) == 0:

    print("\n沒有符合最低出席人數的候選時段！")

else:

    result_df = pd.DataFrame(candidate_slots)

    # 依總分、出席人數排序
    result_df = result_df.sort_values(
        by=["總分", "出席人數", "日期", "時段"],
        ascending=[False, False, True, True],
        key=lambda col: (
            col.map({
                slot: i for i, slot
                in enumerate(time_slots)
            })
            if col.name == "時段"
            else col
        )
    ).reset_index(drop=True)

    # 加入排名
    result_df.insert(
        0,
        "排名",
        range(1, len(result_df) + 1)
    )

    # ======================================
    # 8. 顯示候選時段與出席名單
    # ======================================

    print("\n========== 候選時段排序結果 ==========")

    for _, row in result_df.iterrows():

        print(f"\n第 {row['排名']} 名")

        print(
            f"日期：{row['日期']} "
            f"({row['星期']})"
        )

        print(f"時段：{row['時段']}")

        print(f"出席人數：{row['出席人數']} 人")

        print(f"是否假日：{row['是否假日']}")

        print(f"假日加權：{row['假日加權']}")

        print(f"總分：{row['總分']}")

        print("可出席選手：")

        for player in row["可出席選手"]:
            print(" -", player)

        print("----------------------------------")

    # 顯示完整結果表格
    print("\n========== 完整候選時段表格 ==========")

    display(result_df)

    # 匯出排序結果
    result_df.to_csv(
        "候選時段排序結果.csv",
        index=False,
        encoding="utf-8-sig"
    )

    print("\n已完成候選時段排序！")

    files.download("候選時段排序結果.csv")
