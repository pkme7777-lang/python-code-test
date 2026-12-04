#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""
NoConditionHunter PRO v22.3.19-HOTFIX64
+ ★HOTFIX64: 일반 상승-눌림-반등 패턴 재설계 — 고정 봉 나열 제거, 최근 상승 파동·눌림·반등 돌파를 유연하게 추적 (주문/매도/계좌/키움 API는 HOTFIX63 그대로)
+   1) 최근 12개 완성 1분봉에서 0.8% 이상 상승 파동의 고점 탐색
+   2) 고점 이후 1~5개 봉의 0.35~2.5% 눌림 허용 (횡보/꼬리/동일 종가 허용, 눌림 거래대금 과열만 제한)
+   3) 눌림 최근 2개 봉 고가 회복 돌파 + 2초 유지 + 눌림저점 대비 0.2% 반등 확인
+   4) 추격 상한 0.6%, 체결강도/호가/5초 매수대금/1분 거래대금 확인
+   5) 새 경로 활성 중 기존 엄격 눌림검출 경로는 우회하여 이중·상충 매수 기준 방지
+   근거: 기존 SEQ는 큰양봉 직후 반드시 양봉, 눌림봉 종가 연속 하락, 마지막 눌림봉 고가 단일 돌파를 요구해 실제 횡보형 눌림을 놓치는 구조
+ ★HOTFIX63: C9 현재봉 상승률 상한 1.5→2.5%, C8A 매수세 증가 기준 완화, C4 체결강도·호가비율 기준 문서화 정합성 수정 (그 외 HOTFIX62 그대로)
+   근거: 085620 사례 및 최근 2주 C11=0 기록 — C9 상한으로 강한 반등이 확인 단계에서 영구 삭제되는 문제 방지, C8A 상대 매수대금 기준 완화
+ ★HOTFIX62: 순서 패턴 매수 경로 추가 "1%이상 양봉 > 양봉 > 눌림 > 눌림 > 반등확인" (기존 눌림반등 로직/주문/체결/매도/HTS API 는 HOTFIX61 그대로 병행)
+   근거: 2026-12-01 로그 — 기존 방식은 틱 하나에서 조건이 맞으면 그 가격을 신호로 등록한 뒤 +0.15% 추가 상승을 기다려 대부분 이어서 오르지 않고 탈락(C0),
+         오후에는 호출의 87%가 D03(큰 양봉 없음). 봉 구조 자체를 신호로 삼아 진입 지점을 "마지막 눌림 봉 고가 돌파"로 명확히 한다.
+   패턴(1분봉 완성봉 기준): 큰양봉(몸통≥1.0%, 종가위치/윗꼬리/거래량 기존 기준) → 둘째 양봉(종가가 큰양봉 종가 이상)
+         → 눌림 봉 2~4개(종가가 직전 봉 종가 이하, 저점이 큰양봉 시가 위) → 진행봉 가격이 마지막 눌림 봉 고가를 돌파
+   확인: 돌파 3초 유지 → 고점과 0.2% 이상 거리 / 체결강도 90·호가비율 4.0 / 5초 매수대금(상대기준) / 시가등락률 / 1분 거래대금 → _buy
+   퍼널 라벨 S* (순서패턴 그룹) 추가, 대기 중 종목 수를 하트비트에 표시
+ ★HOTFIX61: HOTFIX60 실거래 로그(2026-12-01 09:00~09:09) 기준 1건만 수정 + 진단 로그 보강 (그 외 전부 HOTFIX60 그대로)
+   1) C3B(반등지속성): 최근 3틱 비하락+순상승 → 최근 5초 가격이 5초 평균 이상이고 5초 시작가 이상
+      (근거: 확인 구간 최다 탈락 게이트, 분당 842/285/66/22회. 동일가 틱이 많은 종목은 3틱 순상승이 거의 불가능)
+   2) 확인 탈락 로그(C1/C2)에 게이트별 탈락 횟수(C0 제외) 추가 — 다음 병목 즉시 식별용
+ ★HOTFIX60: HOTFIX58/59 모두 매매 0건 → 반등 확인(C) 단계의 구조 문제 수정 (검출기 D*, 주문 B*, 매도, HTS API 는 HOTFIX58 그대로)
+   1) C7: 5초 매수대금 고정 기준(2~3천만 원)이 P9(1분 1,500만 원)·D20(봉당 3천만 원) 통과 종목 수급 대비 5~10배 과다 → 최근 60초 평균 수급 대비 상대 기준(상한은 Config 값)
+   2) C8/C8A: 마지막 1초 매수대금 고정 500만/800만 원 → C7 기준에 비례한 상대 기준
+   3) C4: 호가잔량/체결강도 한 틱 스냅샷으로 대기 신호를 영구 삭제하던 것 → 삭제 없이 대기(타임아웃 45초가 정리)
+   4) C3B: 3틱 "엄격 연속 상승" → 3틱 비하락 + 순상승 (동일가 틱이 많은 저가주 영구 탈락 방지)
+   5) P8/P9 탈락 시에도 D99 에서 소모된 60초 쿨다운이 남아 같은 종목이 1분간 재평가되지 않던 문제 → 쿨다운 환불
+   6) C9 상한 0.6% → 1.5%, C10 비율 1.0, C0 최소 상승 0.15%
+   7) 진단 로그 추가: 반등확인대기 등록(P10), 확인 통과(C11), 확인 탈락(C1/C2: 마지막으로 막힌 게이트·최고 상승률)
+ HOTFIX59: C3A(눌림저점 +0.3% 회복), C3B(반등 지속성), C8A(매수세 증가 강도) 추가 — 60 에서 C3B/C8A 기준을 상대화/완화
+ ★HOTFIX58: HOTFIX54 기준 + 며칠째 매매 0건 해소를 위한 게이트 정밀 완화 (그 외 로직/주문/체결/매도/HTS API 전부 HOTFIX54 그대로)
+   [검출기 단계]
+   1) PULLBACK_BREAKOUT_WINDOW 10 → 60 (큰 양봉 탐색 범위 확대, D03/D06 대량 탈락 해소)
+   2) 큰 양봉 후보 선정 시 몸통(1.3%)/종가위치/윗꼬리 조건을 통과한 봉만 후보로 선정
+      (기존: 몸통 최대 봉만 뽑고 D07/D08에서 탈락 → 조건 통과 봉이 따로 있어도 놓침)
+   3) PULLBACK_DROP_MIN_PCT 1.0 → 0.7 (D12 눌림부족 0.59~0.83% 근접 탈락 구제)
+   4) REBOUND_AMT_MULT 1.5 → 1.2 (D18)
+   5) static ma_ratio 0.98 → 0.93 및 장초반 MA10 미산출(ma_long_3m==0) 시 MA7 존재하면 안전 통과 (P5)
+   [사전 게이트]
+   6) OPEN_RATE_MIN / PB_QUALITY_OPEN_RATE_MIN 3.0 → 1.0 (P8, C5)
+   7) PB_QUALITY_AMT_1M_MIN 20,000,000 → 15,000,000 (P9)
+   [반등 확인 단계]
+   8) PB_CONFIRM_MIN_GAIN_PCT 0.3 → 0.1 (C0, 5천~1만원대 종목은 호가 1틱이 0.1~0.2%라 +0.3%는 사실상 불가)
+   9) PB_CONFIRM_BUY_AMT_MIN 50,000,000 → 20,000,000 (C7)
+  10) PB_CONFIRM_VOL_RATIO_MIN 1.2 → 0.8 (C10)
+  11) PB_CONFIRM_POWER_MIN 100 → 90, PB_CONFIRM_ASK_BID_RATIO 2.0 → 4.0 (C4)
+   [버그 수정]
+  12) C3: 등록 시 D17은 최대 4%까지 허용하는데 확인 단계 C3는 2%(PB_REBOUND_MAX_HARD)로 취소하던 기준 불일치 → 신호의 rebound_max_pct로 통일
+  13) C10: 직전 봉 거래량 0일 때 vol_ratio가 0이 되어 무조건 탈락하던 계산 오류 → 999.0 통과
+  14) C2: 하드코딩 45.0 → Config.PB_CONFIRM_EARLY_ABORT_SEC (값은 동일 45초)
+  15) 퍼널 라벨 문자열을 바뀐 기준값에 맞게 수정 (판정 로직 무관)
+ ★HOTFIX54: "큰 양봉 → 눌림 확인 → 반등 확인 → 매수" 계획에 맞춰 후보 봉 선정 방식을 스위치로 분리 (그 외 로직 전부 HOTFIX53 그대로)
+   - 신규 Config.PB_REQUIRE_NEW_HIGH (기본 False)
+       True  : 기존 동작 그대로 (직전 30봉 고점을 넘긴 양봉 중 종가가 가장 높은 봉을 후보로)
+       False : 신고가 돌파 불요. 진행봉을 제외한 최근 PULLBACK_BREAKOUT_WINDOW 봉 중
+               양봉의 몸통%가 가장 큰 봉을 후보(큰 양봉)로 선정
+   - 근거: 2026-11-19 오후(HOTFIX53) D03 돌파봉없음이 호출의 90% 이상,
+          2026-11-20 14:30(기존 로직) 은 후보 봉이 "가장 최근의 작은 신고가 봉"(몸통 0.1~0.9%)으로 잡혀 D06 에서 95% 이상 탈락
+   - 이후 큰 양봉 판정(D06~D10), 눌림(D11~D15), 반등(D16~D18), 확인 단계(C*), 주문(B*) 은 변경 없음
+ ★HOTFIX53: 파라미터 1개만 변경 (나머지 로직/파라미터 전부 HOTFIX52 그대로)
+   - BREAKOUT_BODY_MIN_PCT: 1.5 → 1.3
+   - 근거: HOTFIX52 퍼널 로그(2026-11-19 10:29~11:00)에서 검출기 호출의 100%가 D03/D04/D06에서 탈락,
+          D06 몸통부족 로그에 1.32~1.45% 근접 탈락 종목(035760, 200130, 013990, 034120, 101730)이 반복 출현
+   - D06 퍼널 라벨 문자열만 "(<1.5%)" → "(<1.3%)" 로 수정 (로그 표기 일치, 판정 로직 무관)
+ ★HOTFIX52: HOTFIX51 의 safe_int / safe_float 부호 보존(HOTFIX50) 회귀 되돌림 (이 1곳만 변경)
+   - 문제: 키움 가격 필드는 +/- 부호가 붙어 오는데, 부호 보존 이후 초기봉 TR(opt10080)의
+          시가/고가/저가가 음수인 봉이 통째로 버려지고, 종가가 음수인 봉은 음수 종가로 오염,
+          체결(Chejan) 체결가/수량이 음수면 price > 0 조건에서 체결 무시
+   - 수정: safe_int / safe_float 를 HOTFIX48 방식(부호 제거, max(0, ...))으로 복원
+   - 첫 틱 거래량 유실은 HOTFIX50 의 delta_vol = trade_volume_abs 로 이미 해결되어 있어 부호 보존 불필요
+   - 매도 판정은 trade_volume_str.startswith("-") 로 원본 문자열을 보므로 영향 없음
+ HOTFIX50 유지: C5 무한대기 해소, C10 최소 5초 정규화, C9 분봉전환 보정,
  PULLBACK_BREAKOUT_WINDOW 10 복원, 첫 틱 거래량 보존,
  MAX_REALTIME_GAP_PCT 0.5
+ HOTFIX51 정밀 수정 4곳만 변경, 나머지 로직 전부 원본 그대로:
  1) C9: tm_sec<10 대용 검사 -> 신호 버킷 vs 현재 버킷 비교, 분 변경 시에만 C9 스킵
  2) C10: max(5, tm_sec) -> 버킷 시작 시각 기준 elapsed = ts - bucket_start, 5초 미만은 대기
  3) C5/request_prev_close: 틱마다 force 재요청으로 죽은 큐에 쌓이던 누수 차단,
     force 실패 시 _open_price_retry_queue가 아닌 _prev_close_request_queue 사용
  4) _on_real_data: trade_volume_abs = abs(safe_int(...)) 로 매도 첫 틱 delta_vol 소실 회귀 수정
"""

import sys
import time
import os
import shutil
import pickle
import traceback
from collections import deque
from datetime import datetime
import math
from typing import Optional, Dict, Any
from dataclasses import dataclass, field

from PyQt5.QtWidgets import QApplication, QMainWindow
from PyQt5.QAxContainer import QAxWidget
from PyQt5.QtCore import QTimer


def safe_int(v, default=0):
    try:
        if v is None:
            return default
        v = str(v).strip()
        if v in ("", "None", "nan", "N/A"):
            return default
        # ★수정(v22.3.16-HOTFIX52): 부호 보존 되돌림 — "-" 제거 (HOTFIX48 방식 복원)
        v = v.replace(",", "").replace("+", "").replace("-", "").strip()
        if v == "":
            return default
        val = int(float(v))
        return max(0, val)
    except:
        return default


def safe_float(v, default=0.0):
    try:
        if v is None:
            return default
        v = str(v).strip()
        if v in ("", "None", "nan", "N/A"):
            return default
        # ★수정(v22.3.16-HOTFIX52): 부호 보존 되돌림 — "-" 제거 (HOTFIX48 방식 복원)
        v = v.replace(",", "").replace("+", "").replace("-", "").strip()
        if v == "":
            return default
        val = float(v)
        return max(0.0, val)
    except:
        return default


def clean_price(v):
    try:
        if v is None:
            return 0
        v = str(v).strip()
        if v in ("", "None", "nan", "N/A"):
            return 0
        v = v.replace("+", "").replace("-", "").replace(",", "").strip()
        return int(v) if v else 0
    except:
        return 0


def _fmt_fails(pstate):  # ★수정(v22.3.18-HOTFIX61): 확인 대기 종목의 게이트별 탈락 횟수 요약
    try:
        items = sorted(pstate.get("fails", {}).items(), key=lambda x: -x[1])[:4]
        return ", ".join(f"{k}:{v}" for k, v in items) if items else "-"
    except Exception:
        return "-"


class Config:
    PRICE_MIN = 1000
    PRICE_MAX_RATIO = 1.18
    SPREAD_MAX = 0.02
    POWER_MIN = 80.0
    POWER_MAX = 250.0
    MAX_GAP_PCT = 15.0
    ADX_PERIOD = 5
    DMI_PERIOD = 5
    MA_PERIOD = 7
    MA_LONG_PERIOD = 10
    VOLUME_SURGE_RATIO = 1.5
    AMOUNT_SURGE_RATIO = 1.5
    MOMENTUM_MIN = 0.1
    MOMENTUM_MAX = 0.4
    CONSOLIDATION_RANGE_MIN = 1.5
    CONSOLIDATION_RANGE_MAX = 6.0
    PULLBACK_DROP_MIN = 0.8
    PULLBACK_DROP_MAX = 2.0
    BREAKOUT_PRICE_RATIO = 0.998
    BREAKOUT_MAX_DISTANCE_PCT = 0.5
    PULLBACK_RECOVERY_RATE = 0.3
    CONSOLIDATION_LOOKBACK = 5
    UPPER_SHADOW_MAX = 40.0
    SKIP_BARS_SHORT = 60
    SKIP_MA_CROSS = 30
    SKIP_BELOW_MA20 = 15
    SKIP_POWER_LOW = 10
    SKIP_AMT_DEC = 10
    BUY_AMOUNT = 1_000_000
    MAX_PORTFOLIO_SIZE = 10
    INIT_BARS_1M = 200
    PATTERN_BARS_MIN = 2
    MAX_ACTIVE_STOCKS = 200
    CONDITION_NAME = "슈팅헌터자동"
    LOG_DIR = os.path.join(os.path.expanduser("~"), "trading_logs")
    STATE_FILE = os.path.join(os.path.expanduser("~"), "trading_state.pkl")
    PROCESS_INTERVAL = 0.1
    MAX_TICKS_PER_LOOP = 10000
    REAL_DATA_INTERVAL = 0
    ORDER_INTERVAL = 0.5
    EXIT_GRACE_SECONDS = 120
    REAL_REG_BATCH_SIZE = 50
    MAX_DAILY_ORDERS = 999999
    FORCE_RESET_DAILY_ORDER = False
    TR_REQUEST_INTERVAL = 1.0
    TR_MAX_RETRY = 5
    TR_REQ_TIMEOUT = 5.0
    PENDING_TIMEOUT = 30.0
    ALLOW_REBUY_SAME_DAY = False
    PREV_CLOSE_BATCH_SIZE = 10
    PREV_CLOSE_FALLBACK_RATIO = 0.98
    PREV_CLOSE_CACHE_TTL = 14400
    AUTO_SYNC_INTERVAL = 60
    BUY_START_HOUR = 9
    BUY_START_MIN = 0
    BUY_END_HOUR = 15
    BUY_END_MIN = 0
    STATS_PRINT_HOUR = 15
    STATS_PRINT_MIN = 30
    FID_PRICE = 10
    FID_ASK = 27
    FID_BID = 28
    FID_CUM_VOL = 13
    FID_TRADE_VOL = 15
    FID_POWER = 228
    FID_SELL_BUY = 907
    BAR_SECONDS_3M = 180.0
    MIN_PROJECTION_ELAPSED = 30.0
    MIN_5S_AMOUNT = 100_000_000
    SURGE_MIN_VALUE = 20_000_000
    SURGE_MULTIPLE = 2.5
    SURGE_MIN_BUY_RATIO = 0.70
    SURGE_BASELINE_SECONDS = 15
    SURGE_SECONDS = 5
    SURGE_MIN_BASELINE_TICKS = 5
    SURGE_COOLDOWN_SECONDS = 10
    SURGE_STRENGTH_SLOPE_MIN = 0.2
    SURGE_BUY_VALUE_MIN = 20_000_000
    SURGE_BUY_BURST_MULT = 3.0
    SURGE_BUY_BASELINE_LOOKBACK = 60
    SURGE_BUY_BASELINE_EXCLUDE = 5
    SURGE_BUY_FLOOR_EARLY = 30_000_000
    SURGE_BUY_FLOOR_MORNING = 20_000_000
    SURGE_BUY_FLOOR_LUNCH = 10_000_000
    SURGE_BUY_FLOOR_AFTERNOON = 15_000_000
    SURGE_BUY_EARLY_END_HOUR = 9
    SURGE_BUY_EARLY_END_MIN = 30
    SURGE_BUY_MORNING_END_HOUR = 11
    SURGE_BUY_MORNING_END_MIN = 30
    SURGE_BUY_LUNCH_END_HOUR = 14
    SURGE_BUY_LUNCH_END_MIN = 0
    # ★수정(v22.3.16-HOTFIX58): 3.0 → 1.0 (C5 시가등락률 기준 완화, 장중 1~2%대 반등 우량 패턴 구제)
    OPEN_RATE_MIN = 1.0
    OPEN_PRICE_RETRY_MAX = 5
    OPEN_PRICE_RETRY_INTERVAL = 3.0
    MOMENTUM_SHORT_PERIOD = 5
    MOMENTUM_LONG_PERIOD = 20
    MOMENTUM_THRESHOLD = 0.25
    MOMENTUM_THRESHOLD_EARLY = 0.12
    MOMENTUM_THRESHOLD_NORMAL = 0.25
    MOMENTUM_EARLY_END_HOUR = 9
    MOMENTUM_EARLY_END_MIN = 30
    MOMENTUM_WEIGHT = 0.4
    CONDITION_EVENT_DEDUP_SECONDS = 0.3
    SURGE_FAIL_LOG_INTERVAL = 5.0
    DEBUG_LOG_LIMIT = 3
    BREAKOUT_TIMEOUT_SECONDS = 900.0
    TIER_ENABLED = False
    TIER1_RATIO = 0.30
    TIER2_RATIO = 0.40
    TIER3_RATIO = 0.30
    TIER2_TRIGGER_SECONDS = 5.0
    TIER3_TRIGGER_SECONDS = 10.0
    TIER2_MIN_GAIN_PCT = 0.3
    TIER3_MIN_GAIN_PCT = 0.8
    TIER_ABORT_DROP_PCT = -1.5
    TIER_SURGE_ACTIVE_LOOKBACK = 3.0
    TIER_SURGE_ACTIVE_MIN_BUY_RATIO = 0.60
    TIER_MAX_RETRY = 3
    FEE_RATE = 0.00015
    TAX_RATE = 0.0020
    USB_BACKUP_ENABLED = True
    USB_BACKUP_DRIVE = "E:"
    USB_BACKUP_DIR = "trading_backup"
    USB_BACKUP_INTERVAL = 300.0
    SURGE_DYNAMIC_ENABLED = True
    SURGE_ABS_FLOOR = 2_000_000
    SURGE_LIQUIDITY_K = 8.0
    SURGE_DYNAMIC_MAX_MULT = 3.0
    PB_MODE_ONLY = False
    PULLBACK_MODE_START_HOUR = 9
    PULLBACK_MODE_START_MIN = 0
    PULLBACK_LOOKBACK_BARS = 30
    # ★수정(v22.3.16-HOTFIX58): 10 → 60 (큰 양봉 탐색 범위 확대, 최근 10분 내 큰 양봉이 없어 D03/D06에서 대량 탈락)
    PULLBACK_BREAKOUT_WINDOW = 60
    # ★수정(v22.3.16-HOTFIX58): 1.0 → 0.7 (D12 눌림부족 0.59~0.83% 근접 탈락 구제)
    PULLBACK_DROP_MIN_PCT = 0.7
    PULLBACK_DROP_MAX_PCT = 3.0
    REBOUND_MIN_PCT = 0.5
    PULLBACK_NEAR_HIGH_PCT = 0.995
    BREAKOUT_AMT_MULT = 1.5
    # ★수정(v22.3.16-HOTFIX53): 1.5 → 1.3 (D06 몸통부족 근접 탈락 구제, 퍼널 로그 근거)
    BREAKOUT_BODY_MIN_PCT = 1.3
    BREAKOUT_UPPER_SHADOW_RATIO_MAX = 0.3
    BREAKOUT_CLOSE_POSITION_MIN = 0.85
    PULLBACK_AMT_SHRINK = 0.7
    # ★수정(v22.3.16-HOTFIX58): 1.5 → 1.2 (D18 반등거래량 배율 완화)
    REBOUND_AMT_MULT = 1.2
    MIN_RECENT_AMT_5BARS = 30_000_000
    PULLBACK_COOLDOWN_SECONDS = 60.0
    PULLBACK_MIN_AFTER_BARS = 1
    PULLBACK_LOW_STABLE_RATIO = 0.9998
    INIT_BAR_LABEL_IS_END = False
    PB_DYN_ENABLED = False
    PB_DYN_MIN_AMT_1M = 5_000_000
    PB_DYN_MAX_AMT_1M = 1_000_000_000
    PB_DYN_ANCHORS = {
        "breakout_amt_mult": (2.0, 1.2),
        "rebound_amt_mult": (1.8, 1.05),
        "pullback_drop_min": (0.5, 0.15),
        "pullback_drop_max": (5.5, 3.0),
        "rebound_min_pct": (0.08, 0.02),
        "breakout_window": (30, 10),
        "ma_ratio": (0.95, 0.99),
        "open_rate_min": (-1.0, 0.5),
        "pullback_amt_shrink": (0.92, 0.98),
        "min_after_bars": (1, 2),
    }
    PB_DYN_ABS_FLOOR = 2_000_000
    PB_DYN_ABS_K = 0.40
    PB_DYN_ABS_CAP = 100_000_000
    PB_DYN_HARD_FLOOR_AMT = 3_000_000
    CONSOL_ENABLED = True
    CONSOL_LOOKBACK_BARS = 20
    CONSOL_MIN_BARS = 12
    CONSOL_RANGE_MAX_PCT = 1.2
    CONSOL_BREAKOUT_PCT = 0.4
    CONSOL_MAX_GAIN_PCT = 0.8
    CONSOL_BREAKOUT_AMT_MULT = 1.5
    CONSOL_DRYUP_RATIO = 0.7
    CONSOL_COOLDOWN_SECONDS = 60.0
    CONT_ENABLED = False
    CONT_TIER1_RATIO = 0.40
    CONT_TIER2_RATIO = 0.60
    CONT_TIER2_TRIGGER_SEC = 5.0
    CONT_TIER2_MIN_GAIN_PCT = 0.20
    CONT_ABORT_DROP_PCT = -0.5
    REENTRY_COOLDOWN_SECONDS = 60.0
    CONSOL_OPEN_RATE_MIN = 0.3
    # ★수정(HOTFIX50): 0.3 → 0.5 (급등주 틱 간 튐으로 인한 B08 오탈락 방지)
    MAX_REALTIME_GAP_PCT = 0.5
    MAX_ASK1_GAP_PCT = 0.5
    MAX_CONT_GAP_PCT = 0.5
    PB_PRIORITY_ONLY = True
    PB_REBOUND_MIN_HARD = 0.05
    PB_NEAR_HIGH_HARD = 0.995
    PB_LOG_REJECT = True
    PB_REBOUND_MAX_HARD = 2.0
    PB_CONFIRM_ENABLED = True
    PB_CONFIRM_MIN_SEC = 5.0
    # ★수정(v22.3.16-HOTFIX58): 0.3 → 0.1 (C0 병목 해소, 5천~1만원대 종목은 호가 1틱이 0.1~0.2%)
    PB_CONFIRM_MIN_GAIN_PCT = 0.15  # ★수정(v22.3.17-HOTFIX60): 0.1 → 0.15 (HOTFIX59 의 0.35 는 저가주 호가 1틱 대비 과다)
    PB_CONFIRM_TIMEOUT_SEC = 60.0
    PB_CONFIRM_MAX_DROP_PCT = 1.0
    # ★수정(v22.3.16-HOTFIX58): 50,000,000 → 20,000,000 (C7 5초 매수대금 현실화)
    PB_CONFIRM_BUY_AMT_MIN = 30_000_000  # ★수정(v22.3.17-HOTFIX60): C7 상한(핫한 종목 기준). 실제 기준은 아래 REL/FLOOR 로 종목 수급에 맞춰 낮춰짐
    PB_CONFIRM_BUY_AMT_FLOOR = 5_000_000  # ★수정(v22.3.17-HOTFIX60): C7 하한
    PB_CONFIRM_BUY_AMT_REL = 1.2  # ★수정(v22.3.17-HOTFIX60): C7 = 최근 60초 평균 5초 거래대금 × 1.2 (상한/하한 적용)
    SEQ_ENABLED = True  # ★HOTFIX64: 일반 상승-눌림-반등 진입 경로 사용
    SEQ_PRIMARY_ONLY = True  # ★HOTFIX64: 새 패턴 경로 활성 시 구형 엄격 눌림 검출 경로 우회
    SEQ_LOOKBACK_BARS = 12  # ★HOTFIX64: 상승 파동 탐색 완성 1분봉 범위
    SEQ_MIN_IMPULSE_PCT = 0.8  # ★HOTFIX64: 선행 저점 대비 고점 상승 최소 폭
    SEQ_MAX_PULLBACK_BARS = 5  # ★HOTFIX64: 고점 이후 눌림 완성봉 최대 개수
    SEQ_PULLBACK_MIN_PCT = 0.35  # ★HOTFIX64: 고점 대비 눌림 최소 폭
    SEQ_PULLBACK_MAX_PCT = 2.5  # ★HOTFIX64: 고점 대비 눌림 최대 폭
    SEQ_PB_AMT_RATIO_MAX = 1.5  # ★HOTFIX64: 눌림 평균 거래대금/상승 파동 평균 거래대금 상한
    SEQ_REBOUND_MIN_PCT = 0.20  # ★HOTFIX64: 눌림 저점 대비 반등 최소 폭
    SEQ_HOLD_SEC = 2.0  # ★HOTFIX64: 눌림 단기 고점 돌파 유지 시간
    SEQ_TIMEOUT_SEC = 90.0  # ★HOTFIX64: 패턴 포착 후 대기 만료
    SEQ_MAX_CHASE_PCT = 0.6  # ★HOTFIX64: 돌파 기준 추격 허용 상한
    SEQ_MIN_DISTANCE_FROM_HIGH_PCT = 0.2  # 구버전 호환용 유지(새 진입 판정에서는 사용하지 않음)
    SEQ_POWER_MIN = 90.0  # 체결강도 하한 유지
    SEQ_ASK_BID_RATIO = 4.0  # 매도1잔량/매수1잔량 상한 유지
    SEQ_BUY_AMT_CAP = 20_000_000  # ★HOTFIX64: 5초 매수대금 기준 상한
    SEQ_BUY_AMT_FLOOR = 2_000_000  # ★HOTFIX64: 5초 매수대금 기준 하한
    SEQ_BUY_AMT_REL = 0.8  # ★HOTFIX64: 최근 60초 평균 거래대금 기반 상대 기준
    PB_CONFIRM_REBOUND_TICKS = 3  # ★수정(v22.3.17-HOTFIX60): C3B 반등 지속성 확인 틱 수
    PB_CONFIRM_AMT_WINDOW = 5.0
    PB_CONFIRM_BUY_WEIGHT = True
    PB_CONFIRM_CURRENT_BAR_MIN = 0.1
    PB_CONFIRM_CURRENT_BAR_MAX = 2.5  # ★수정(v22.3.19-HOTFIX63): 1.5 → 2.5 (C9 강한 반등 영구 삭제 방지)
    # ★수정(v22.3.16-HOTFIX58): 1.2 → 0.8 (C10 직전봉 대비 초당 거래량 비율 완화)
    PB_CONFIRM_VOL_RATIO_MIN = 1.0  # ★수정(v22.3.17-HOTFIX60): 0.8 → 1.0 (눌림봉 대비 현재봉 초당 거래량이 같거나 많아야 함)
    PB_MIN_DISTANCE_FROM_HIGH_PCT = 0.3
    # ★수정(v22.3.16-HOTFIX58): 3.0 → 1.0 (P8 시가등락률 품질 게이트 완화)
    PB_QUALITY_OPEN_RATE_MIN = 1.0
    # ★수정(v22.3.16-HOTFIX58): 20,000,000 → 15,000,000 (P9 1분 거래대금 게이트 완화)
    PB_QUALITY_AMT_1M_MIN = 15_000_000
    PB_SKIP_LOG_THROTTLE_SEC = 60.0
    # ★수정(v22.3.16-HOTFIX58): 100.0 → 90.0 (C4 체결강도 완화)
    PB_CONFIRM_POWER_MIN = 90.0  # ★수정(v22.3.19-HOTFIX63): HOTFIX58 완화 의도(90) 문서화 및 적용
    # ★수정(v22.3.16-HOTFIX58): 2.0 → 4.0 (C4 매도/매수 호가잔량 비율 완화, 상승 종목 매도벽 허용)
    PB_CONFIRM_ASK_BID_RATIO = 4.0  # ★수정(v22.3.19-HOTFIX63): HOTFIX58 완화 의도(4.0) 문서화 및 적용
    PB_CONFIRM_EARLY_ABORT_SEC = 45.0
    PB_SLOPE_ENABLED = False
    PB_SLOPE_INTERVAL_SEC = 2.0
    PB_SLOPE_BUCKETS = 3
    PB_SLOPE_MIN_RECENT_AMT = 5_000_000
    # ★수정(v22.3.16-HOTFIX54): 후보 봉 선정 스위치. False = 큰 양봉(몸통 최대)만으로 후보 선정, True = 기존(30봉 고점 돌파 필수)
    PB_REQUIRE_NEW_HIGH = False
    PB_FUNNEL_ENABLED = True
    PB_FUNNEL_INTERVAL_SEC = 60.0
    TICK_WATCHDOG_ENABLED = True
    TICK_STALL_SECONDS = 60.0
    TICK_WATCHDOG_COOLDOWN = 120.0
    ACCOUNT_NO = ""
    ACCOUNT_INDEX = 0
    TS_ENABLED = True
    TS_TARGET_PROFIT = 0.9
    TS_TRAILING_DROP = 0.3
    TS_SELL_WAIT_SEC = 1.5
    TS_CANCEL_WAIT_SEC = 3.0
    EXIT_RETRY_COOLDOWN_SECONDS = 1.0
    EXIT_MAX_RETRY = 3
    SL_ENABLED = True
    SL_STOP_LOSS_PCT = -0.8
    PYTHON_EMERGENCY_EXIT_ENABLED = True
    PYTHON_EMERGENCY_STOP_LOSS_PCT = -1.2
    PYTHON_EMERGENCY_TIMEOUT_SEC = 3600.0
    EMERGENCY_EXIT_COOLDOWN = 10.0


class Logger:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._init()
        return cls._instance

    def _init(self):
        os.makedirs(Config.LOG_DIR, exist_ok=True)
        self.log_file = (
            f"{Config.LOG_DIR}/trade_{datetime.now().strftime('%Y%m%d')}.log"
        )

    def _write(self, level, msg):
        ts = datetime.now().strftime("%Y-%m-%d %H:%M:%S.%f")[:-3]
        line = f"[{ts}] [{level}] {msg}"
        print(line)
        try:
            with open(self.log_file, "a", encoding="utf-8") as f:
                f.write(line + "\n")
        except Exception as e:
            print(f"⚠ 로그 쓰기 실패: {e}")

    def info(self, msg):
        self._write("INFO", msg)

    def warning(self, msg):
        self._write("WARN", msg)

    def error(self, msg):
        self._write("ERROR", msg)

    def debug(self, msg):
        self._write("DEBUG", msg)


log = Logger()


class FunnelStats:
    def __init__(self):
        self.calls = {}
        self.codes = {}

    def hit(self, reason, code=""):
        if not Config.PB_FUNNEL_ENABLED:
            return
        try:
            self.calls[reason] = self.calls.get(reason, 0) + 1
            s = self.codes.get(reason)
            if s is None:
                s = set()
                self.codes[reason] = s
            if code:
                s.add(code)
        except Exception:
            pass

    def snapshot_and_reset(self):
        calls, codes = self.calls, self.codes
        self.calls = {}
        self.codes = {}
        return calls, codes


class StateManager:
    @staticmethod
    def save(engine):
        data = {
            "portfolio": {k: v.to_dict() for k, v in engine.portfolio.items()},
            "failed_codes": list(engine.failed_codes),
            "stats": engine.stats,
            "order_num": engine.order.order_num,
            "prev_close_cache": {
                k: (v[0], v[1]) for k, v in engine.prev_close_cache.items()
            },
            "daily_order_count": engine.daily_order_count,
            "daily_order_date": engine.daily_order_date.isoformat(),
            "bought_codes": list(engine.bought_codes),
            "hts_selling_codes": list(engine._hts_selling_codes),
            "loss_blocked_codes": list(engine._loss_blocked_codes),
        }
        try:
            with open(Config.STATE_FILE, "wb") as f:
                pickle.dump(data, f)
            log.info(
                f"✅ 상태 저장 (포트: {len(engine.portfolio)}, 재매수금지: {len(engine.bought_codes)}, 매도중: {len(engine._hts_selling_codes)}, 손실차단: {len(engine._loss_blocked_codes)})"
            )
        except Exception as e:
            log.error(f"❌ 저장 실패: {e}")

    @staticmethod
    def load(engine):
        if not os.path.exists(Config.STATE_FILE):
            return False
        try:
            with open(Config.STATE_FILE, "rb") as f:
                data = pickle.load(f)
            for code, pd in data.get("portfolio", {}).items():
                pos = Position(code)
                pos.from_dict(pd)
                engine.portfolio[code] = pos
            failed_raw = data.get("failed_codes", [])
            if isinstance(failed_raw, list):
                engine.failed_codes = set(failed_raw)
            elif isinstance(failed_raw, set):
                engine.failed_codes = failed_raw
            else:
                engine.failed_codes = set()
            engine.stats = data.get(
                "stats",
                {
                    "total_trades": 0,
                    "total_profit_krw": 0,
                    "wins": 0,
                    "losses": 0,
                    "pnl": 0.0,
                    "win_sum": 0.0,
                    "loss_sum": 0.0,
                    "max_profit": -9999.0,
                    "max_loss": 9999.0,
                },
            )
            engine.order.order_num = data.get("order_num", 1)
            prev_data = data.get("prev_close_cache", {})
            for k, v in prev_data.items():
                if isinstance(v, tuple) and len(v) == 2:
                    engine.prev_close_cache[k] = v
                else:
                    engine.prev_close_cache[k] = (v, time.time())
            engine.daily_order_count = data.get("daily_order_count", 0)
            date_str = data.get("daily_order_date")
            if date_str:
                try:
                    engine.daily_order_date = datetime.fromisoformat(date_str).date()
                except:
                    engine.daily_order_date = datetime.now().date()
            else:
                engine.daily_order_date = datetime.now().date()
            engine.bought_codes = set(data.get("bought_codes", []))
            engine._hts_selling_codes = set(data.get("hts_selling_codes", []))
            engine._loss_blocked_codes = set(data.get("loss_blocked_codes", []))
            log.info(
                f"✅ 상태 복구 (포트: {len(engine.portfolio)}, 재매수금지: {len(engine.bought_codes)}, 매도중: {len(engine._hts_selling_codes)}, 손실차단: {len(engine._loss_blocked_codes)})"
            )
            return True
        except Exception as e:
            log.error(f"❌ 복구 실패: {e}")
            return False


class Position:
    def __init__(self, code):
        self.code = code
        self.entries = []
        self.total_qty = 0
        self.avg_price = 0.0
        self.entry_time = time.time()
        self.order_no = None
        self.entry_price = 0.0
        self.highest_price = 0.0
        self.is_selling = False
        self.entry_tier = 0
        self.exit_order_no = ""
        self.exit_order_sent_time = 0.0
        self.exit_cancel_pending = False
        self.exit_cancel_sent_time = 0.0
        self.exit_send_failed = False
        self.exit_last_retry_time = 0.0
        self.exit_reason = ""
        self.exit_retry_count = 0
        self.exit_last_reject_time = 0.0

    def add_entry(self, price, qty):
        self.entries.append((price, qty))
        self.total_qty += qty
        self._update_avg()
        if self.entry_price == 0.0:
            self.entry_price = price
        if self.highest_price <= 0 or price > self.highest_price:
            self.highest_price = price

    def _update_avg(self):
        if self.total_qty == 0:
            self.avg_price = 0.0
            return
        self.avg_price = sum(p * q for p, q in self.entries) / self.total_qty

    def to_dict(self):
        return {
            "code": self.code,
            "entries": self.entries,
            "total_qty": self.total_qty,
            "avg_price": self.avg_price,
            "entry_time": self.entry_time,
            "order_no": self.order_no,
            "entry_price": self.entry_price,
            "highest_price": self.highest_price,
            "is_selling": self.is_selling,
            "entry_tier": self.entry_tier,
            "exit_order_no": self.exit_order_no,
            "exit_order_sent_time": self.exit_order_sent_time,
            "exit_cancel_pending": self.exit_cancel_pending,
            "exit_cancel_sent_time": self.exit_cancel_sent_time,
            "exit_send_failed": self.exit_send_failed,
            "exit_last_retry_time": self.exit_last_retry_time,
            "exit_reason": self.exit_reason,
            "exit_retry_count": self.exit_retry_count,
            "exit_last_reject_time": self.exit_last_reject_time,
        }

    def from_dict(self, d):
        self.entries = d.get("entries", [])
        self.total_qty = d.get("total_qty", 0)
        self.avg_price = d.get("avg_price", 0.0)
        self.entry_time = d.get("entry_time", time.time())
        self.order_no = d.get("order_no", None)
        self.entry_price = d.get("entry_price", 0.0)
        self.highest_price = d.get("highest_price", 0.0)
        self.is_selling = d.get("is_selling", False)
        self.entry_tier = d.get("entry_tier", 0)
        self.exit_order_no = d.get("exit_order_no", "")
        self.exit_order_sent_time = d.get("exit_order_sent_time", 0.0)
        self.exit_cancel_pending = d.get("exit_cancel_pending", False)
        self.exit_cancel_sent_time = d.get("exit_cancel_sent_time", 0.0)
        self.exit_send_failed = d.get("exit_send_failed", False)
        self.exit_last_retry_time = d.get("exit_last_retry_time", 0.0)
        self.exit_reason = d.get("exit_reason", "")
        self.exit_retry_count = d.get("exit_retry_count", 0)
        self.exit_last_reject_time = d.get("exit_last_reject_time", 0.0)
        self._update_avg()


class MACDCalculator:
    def __init__(self, fast=12, slow=26, signal=9):
        self.k_fast = 2 / (fast + 1)
        self.k_slow = 2 / (slow + 1)
        self.k_signal = 2 / (signal + 1)
        self.slow = slow
        self.fast = fast
        self.ema_fast = None
        self.ema_slow = None
        self.ema_signal = None
        self._init_buf = []
        self._initialized = False
        self.macd_line = 0.0
        self.histogram = 0.0
        self.prev_histogram = 0.0

    def update(self, price):
        self.prev_histogram = self.histogram
        if not self._initialized:
            self._init_buf.append(price)
            if len(self._init_buf) >= self.slow:
                self.ema_slow = sum(self._init_buf[-self.slow :]) / self.slow
                self.ema_fast = sum(self._init_buf[-self.fast :]) / self.fast
                self.macd_line = self.ema_fast - self.ema_slow
                self.ema_signal = self.macd_line
                self._initialized = True
            return
        self.ema_fast = self.ema_fast * (1 - self.k_fast) + price * self.k_fast
        self.ema_slow = self.ema_slow * (1 - self.k_slow) + price * self.k_slow
        self.macd_line = self.ema_fast - self.ema_slow
        self.ema_signal = (
            self.ema_signal * (1 - self.k_signal) + self.macd_line * self.k_signal
        )
        self.histogram = self.macd_line - self.ema_signal

    @property
    def is_ready(self):
        return self._initialized


class Stock:
    __slots__ = (
        "code",
        "ticks",
        "ohlc_1m",
        "ohlc_3m",
        "ohlc_5m",
        "last_bucket_1m",
        "last_bucket_3m",
        "last_bucket_5m",
        "_new_1m_bar",
        "_new_3m_bar",
        "_new_5m_bar",
        "ma_3m",
        "ma_long_3m",
        "obv_3m",
        "obv_3m_prev",
        "obv_3m_history",
        "_obv_calculated_this_bar",
        "power_1m_history",
        "power_sum",
        "power_count",
        "vol_5s",
        "window_5s",
        "last_close",
        "last_volume",
        "amt_5s",
        "rate_5s",
        "dmi_plus_3m",
        "dmi_minus_3m",
        "adx_3m",
        "adx_3m_history",
        "amt_history",
        "buy_amt_history",
        "ask_price",
        "bid_price",
        "prev_close",
        "atr_history",
        "macd_calc",
        "_last_force_calc_time",
        "_debug_cnt",
        "_init_done",
        "_10s_buffer",
        "_must_meta",
        "_trading_halted_check",
        "_trading_halted_result",
        "bar_3m_start_ts",
        "_last_is_buy",
        "upper_limit",
        "ask1_price",
        "ask1_volume",
        "ask2_volume",
        "ask3_volume",
        "last_tick_ts",
        "last_quote_ts",
        "_last_power",
        "_momentum_buffer",
        "bid1_price",
        "bid1_volume",
    )

    def __init__(self, code):
        self.code = code
        self.ticks = deque()
        self.ohlc_1m = deque(maxlen=250)
        self.last_bucket_1m = -1
        self._new_1m_bar = False
        self.ohlc_3m = deque(maxlen=80)
        self.last_bucket_3m = -1
        self._new_3m_bar = False
        self.ohlc_5m = deque(maxlen=60)
        self.last_bucket_5m = -1
        self._new_5m_bar = False
        self.ma_3m = 0.0
        self.ma_long_3m = 0.0
        self.obv_3m = 0
        self.obv_3m_prev = 0
        self.obv_3m_history = deque(maxlen=30)
        self._obv_calculated_this_bar = False
        self.power_1m_history = deque(maxlen=30)
        self.power_sum = 0.0
        self.power_count = 0
        self.vol_5s = deque(maxlen=5)
        self.window_5s = deque(maxlen=200)
        self.last_close = 0
        self.last_volume = 0
        self.amt_5s = 0
        self.rate_5s = 0.0
        self.dmi_plus_3m = 0.0
        self.dmi_minus_3m = 0.0
        self.adx_3m = 0.0
        self.adx_3m_history = deque(maxlen=30)
        self.amt_history = deque()
        self.buy_amt_history = deque()
        self.ask_price = 0
        self.bid_price = 0
        self.prev_close = 0
        self.atr_history = deque(maxlen=20)
        self.macd_calc = MACDCalculator(12, 26, 9)
        self._last_force_calc_time = time.time()
        self._debug_cnt = 0
        self._init_done = False
        self._10s_buffer = deque(maxlen=5000)
        self._must_meta = {}
        self._trading_halted_check = 0
        self._trading_halted_result = False
        self.bar_3m_start_ts = 0.0
        self._last_is_buy = True
        self.upper_limit = 0
        self.ask1_price = 0
        self.ask1_volume = 0
        self.ask2_volume = 0
        self.ask3_volume = 0
        self.last_tick_ts = 0.0
        self.last_quote_ts = 0.0
        self._last_power = 0.0
        self._momentum_buffer = deque(maxlen=Config.MOMENTUM_LONG_PERIOD + 5)
        self.bid1_price = 0
        self.bid1_volume = 0

    def load_initial_bars(self, bars_1m):
        if not bars_1m:
            return
        self.ohlc_1m.clear()
        valid_bars = []
        for b in bars_1m:
            if (
                b.get("open", 0) > 0
                and b.get("high", 0) > 0
                and b.get("low", 0) > 0
                and b.get("close", 0) > 0
            ):
                valid_bars.append(b)
        if not valid_bars:
            return
        for b in valid_bars[-Config.INIT_BARS_1M :]:
            self.ohlc_1m.append(
                {
                    "o": b["open"],
                    "h": b["high"],
                    "l": b["low"],
                    "c": b["close"],
                    "v": b["volume"] if b.get("volume", 0) > 0 else 1,
                }
            )
        self._rebuild_3m_from_1m()
        for bar in self.ohlc_1m:
            self.macd_calc.update(bar["c"])
        atr_val = self.calc_atr(10)
        if atr_val > 0:
            self.atr_history.append(atr_val)
        self._calc_indicators_3m()
        self._init_done = True
        self.bar_3m_start_ts = time.time() - Config.BAR_SECONDS_3M
        try:
            now_ts = time.time()
            recent_bars = list(self.ohlc_1m)[-10:]
            n_recent = len(recent_bars)
            for i, b in enumerate(recent_bars):
                bar_amt = float(b["c"]) * float(b["v"])
                if bar_amt > 0:
                    bar_ts = now_ts - (n_recent - 1 - i) * 60.0
                    self.amt_history.append((bar_ts, bar_amt))
        except Exception:
            pass

    def _rebuild_3m_from_1m(self):
        if len(self.ohlc_1m) < 3:
            return
        bars_1m = list(self.ohlc_1m)
        new_3m = []
        for i in range(0, len(bars_1m) - 2, 3):
            group = bars_1m[i : i + 3]
            if len(group) == 3:
                o = group[0]["o"]
                h = max(b["h"] for b in group)
                l = min(b["l"] for b in group)
                c = group[-1]["c"]
                v = sum(b["v"] for b in group)
                new_3m.append({"o": o, "h": h, "l": l, "c": c, "v": v})
        if new_3m:
            self.ohlc_3m = deque(new_3m, maxlen=80)
            self.last_bucket_3m = len(self.ohlc_3m) - 1

    def add_tick(self, ts, price, delta_vol, power, delta_amt):
        self.ticks.append((ts, price, delta_vol, power, delta_amt))
        self._10s_buffer.append((ts, price, power, delta_vol, delta_amt))
        self._momentum_buffer.append((ts, price))

    def add_power(self, power):
        self.power_sum += power
        self.power_count += 1

    def update_amt_history(self, ts, delta_amt, is_buy):
        if delta_amt > 0:
            self.amt_history.append((ts, delta_amt))
            if is_buy:
                self.buy_amt_history.append((ts, delta_amt))
        cutoff = ts - 300
        while self.amt_history and self.amt_history[0][0] < cutoff:
            self.amt_history.popleft()
        while self.buy_amt_history and self.buy_amt_history[0][0] < cutoff:
            self.buy_amt_history.popleft()

    def get_5s_buy_avg(self, now, lookback_seconds=60, exclude_recent_seconds=5):
        if not self.buy_amt_history:
            return 0.0
        end = now - exclude_recent_seconds
        start = end - lookback_seconds
        oldest_ts = self.buy_amt_history[0][0]
        if now - oldest_ts < exclude_recent_seconds + 5:
            return 0.0
        if oldest_ts > start:
            start = oldest_ts
        if end <= start:
            return 0.0
        num_buckets = max(1, int((end - start) // 5))
        total = 0.0
        for i in range(num_buckets):
            b_start = start + i * 5
            b_end = min(b_start + 5, end)
            bucket_sum = sum(
                a for ts, a in self.buy_amt_history if b_start <= ts < b_end
            )
            total += bucket_sum
        return total / num_buckets

    def get_buy_amt_slope(self, now, interval=2.0, buckets=3, min_recent_amt=5_000_000):
        if buckets < 2 or interval <= 0 or not self.buy_amt_history:
            return False, [0.0] * max(buckets, 1)
        bucket_amts = [0.0] * buckets
        oldest_start = now - buckets * interval
        for t, a in self.buy_amt_history:
            if t <= oldest_start or t > now:
                continue
            idx = max(0, int(math.ceil((now - t) / interval)) - 1)
            if idx >= buckets:
                continue
            bucket_amts[idx] += a
        bucket_amts.reverse()
        is_increasing = all(
            bucket_amts[i] < bucket_amts[i + 1] for i in range(len(bucket_amts) - 1)
        )
        has_meaningful_volume = bucket_amts[-1] >= min_recent_amt
        return (is_increasing and has_meaningful_volume), bucket_amts

    def get_weighted_buy_amt(self, now, window=5.0):
        if not self.buy_amt_history:
            n_buckets = max(1, int(window))
            return 0.0, 0.0, [0.0] * n_buckets
        n_buckets = max(1, int(window))
        buckets = [0.0] * n_buckets
        bucket_size = float(window) / float(n_buckets)
        start = now - window
        for t, a in self.buy_amt_history:
            if t <= start or t > now:
                continue
            idx = int((t - start) / bucket_size)
            if idx < 0:
                idx = 0
            elif idx >= n_buckets:
                idx = n_buckets - 1
            buckets[idx] += a
        simple_sum = sum(buckets)
        weighted_sum = sum(buckets[i] * (i + 1) for i in range(n_buckets))
        return simple_sum, weighted_sum, buckets

    def update_window_5s(self, ts, price, delta_amt):
        try:
            self.window_5s.append((ts, price, delta_amt))
            while self.window_5s and ts - self.window_5s[0][0] > 5.0:
                self.window_5s.popleft()
            if len(self.window_5s) >= 2:
                self.amt_5s = sum(item[2] for item in self.window_5s)
                base_price = self.window_5s[0][1]
                last_price = self.window_5s[-1][1]
                self.rate_5s = (
                    ((last_price - base_price) / base_price * 100)
                    if base_price > 0
                    else 0.0
                )
            else:
                self.amt_5s = 0
                self.rate_5s = 0.0
            if self.amt_5s > 0:
                self.vol_5s.append(self.amt_5s)
        except:
            self.amt_5s = 0
            self.rate_5s = 0.0

    def _update_ohlc(self, bucket, price, delta_vol, ohlc_deque, last_bucket):
        if not ohlc_deque:
            ohlc_deque.append(
                {"o": price, "h": price, "l": price, "c": price, "v": delta_vol}
            )
            return bucket, True
        cur = ohlc_deque[-1]
        if bucket == last_bucket:
            cur["c"] = price
            cur["h"] = max(cur["h"], price)
            cur["l"] = min(cur["l"], price)
            cur["v"] += delta_vol
            return bucket, False
        else:
            ohlc_deque.append(
                {"o": price, "h": price, "l": price, "c": price, "v": delta_vol}
            )
            return bucket, True

    def update_ohlc(self, bucket_1m, price, delta_vol, ts=None):
        prev_1m = self.last_bucket_1m
        self.last_bucket_1m, self._new_1m_bar = self._update_ohlc(
            bucket_1m, price, delta_vol, self.ohlc_1m, self.last_bucket_1m
        )
        if self._new_1m_bar and prev_1m != -1:
            self._finalize_1m()
        bucket_3m = bucket_1m // 3
        prev_3m = self.last_bucket_3m
        self.last_bucket_3m, self._new_3m_bar = self._update_ohlc(
            bucket_3m, price, delta_vol, self.ohlc_3m, self.last_bucket_3m
        )
        if self._new_3m_bar:
            self.bar_3m_start_ts = ts if ts else time.time()
        if self._new_3m_bar and prev_3m != -1:
            self._obv_calculated_this_bar = False
            self._calc_indicators_3m()
            self._last_force_calc_time = time.time()
        if time.time() - self._last_force_calc_time > 30:
            if len(self.ohlc_3m) >= 1:
                self._obv_calculated_this_bar = False
                self._calc_indicators_3m()
                self._last_force_calc_time = time.time()
        bucket_5m = bucket_1m // 5
        self.last_bucket_5m, _ = self._update_ohlc(
            bucket_5m, price, delta_vol, self.ohlc_5m, self.last_bucket_5m
        )

    def _finalize_1m(self):
        if self.power_count > 0:
            avg = self.power_sum / self.power_count
            self.power_1m_history.append(avg)
            self.power_sum = 0.0
            self.power_count = 0
        if self.ohlc_1m:
            self.macd_calc.update(self.ohlc_1m[-1]["c"])
        atr_val = self.calc_atr(10)
        if atr_val > 0:
            self.atr_history.append(atr_val)

    def _calc_indicators_3m(self):
        bars = list(self.ohlc_3m)
        if len(bars) == 0 and len(self.ohlc_1m) >= 3:
            self._rebuild_3m_from_1m()
            bars = list(self.ohlc_3m)
        if len(bars) >= Config.MA_PERIOD:
            self.ma_3m = (
                sum(b["c"] for b in bars[-Config.MA_PERIOD :]) / Config.MA_PERIOD
            )
        else:
            self.ma_3m = 0.0
        if len(bars) >= Config.MA_LONG_PERIOD:
            self.ma_long_3m = (
                sum(b["c"] for b in bars[-Config.MA_LONG_PERIOD :])
                / Config.MA_LONG_PERIOD
            )
        else:
            self.ma_long_3m = 0.0
        if not self._obv_calculated_this_bar:
            if len(bars) >= 2:
                prev_bar = bars[-2]
                cur_bar = bars[-1]
                if cur_bar["c"] > prev_bar["c"]:
                    self.obv_3m += cur_bar["v"]
                elif cur_bar["c"] < prev_bar["c"]:
                    self.obv_3m -= cur_bar["v"]
                self.obv_3m_history.append(self.obv_3m)
                self.obv_3m_prev = self.obv_3m
                self._obv_calculated_this_bar = True
        self._calc_adx_dmi_3m()

    def _calc_adx_dmi_3m(self):
        bars = list(self.ohlc_3m)
        period = Config.DMI_PERIOD
        if len(bars) < period + 1:
            self.dmi_plus_3m = self.dmi_minus_3m = self.adx_3m = 0
            return
        tr_list, plus_dm_list, minus_dm_list = [], [], []
        for i in range(1, len(bars)):
            h, l = bars[i]["h"], bars[i]["l"]
            ph, pl, pc = bars[i - 1]["h"], bars[i - 1]["l"], bars[i - 1]["c"]
            tr = max(h - l, abs(h - pc), abs(l - pc))
            up, dn = h - ph, pl - l
            tr_list.append(tr)
            plus_dm_list.append(up if (up > dn and up > 0) else 0)
            minus_dm_list.append(dn if (dn > up and dn > 0) else 0)
        if len(tr_list) < period:
            return
        atr = sum(tr_list[-period:]) / period
        if atr == 0:
            return
        plus_di = (sum(plus_dm_list[-period:]) / period) / atr * 100
        minus_di = (sum(minus_dm_list[-period:]) / period) / atr * 100
        self.dmi_plus_3m = plus_di
        self.dmi_minus_3m = minus_di
        dx = (
            abs(plus_di - minus_di) / (plus_di + minus_di) * 100
            if (plus_di + minus_di) > 0
            else 0
        )
        self.adx_3m_history.append(dx)
        if len(self.adx_3m_history) >= Config.ADX_PERIOD:
            self.adx_3m = (
                sum(list(self.adx_3m_history)[-Config.ADX_PERIOD :]) / Config.ADX_PERIOD
            )

    def calc_atr(self, period=10):
        bars = list(self.ohlc_1m)
        if len(bars) < period + 1:
            return 0.0
        try:
            recent = bars[-(period + 1) :]
            tr_list = []
            for i in range(1, len(recent)):
                pc = recent[i - 1]["c"]
                h, l = recent[i]["h"], recent[i]["l"]
                tr_list.append(max(h - l, abs(h - pc), abs(l - pc)))
            return sum(tr_list) / len(tr_list) if tr_list else 0.0
        except:
            return 0.0

    def calculate_momentum_score(self) -> float:
        if len(self._momentum_buffer) < Config.MOMENTUM_SHORT_PERIOD + 1:
            return 0.0
        current_price = self._momentum_buffer[-1][1]
        if current_price == 0:
            return 0.0
        short_start_idx = max(
            0, len(self._momentum_buffer) - Config.MOMENTUM_SHORT_PERIOD - 1
        )
        short_start_price = self._momentum_buffer[short_start_idx][1]
        short_momentum = (
            (current_price - short_start_price) / short_start_price
            if short_start_price > 0
            else 0
        )
        long_start_idx = max(
            0, len(self._momentum_buffer) - Config.MOMENTUM_LONG_PERIOD - 1
        )
        long_start_price = self._momentum_buffer[long_start_idx][1]
        long_momentum = (
            (current_price - long_start_price) / long_start_price
            if long_start_price > 0
            else 0
        )
        normalized_short = min(1.0, max(0.0, short_momentum / 0.05))
        normalized_long = min(1.0, max(0.0, long_momentum / 0.05))
        return (normalized_short * 0.5) + (normalized_long * 0.5)

    def get_dynamic_surge_min(self, now: float, base_min: float) -> float:
        if not Config.SURGE_DYNAMIC_ENABLED:
            return base_min
        amt_1m = self.get_1m_amt(now, seconds=60)
        if amt_1m <= 0:
            return base_min
        dynamic = (amt_1m / 12.0) * Config.SURGE_LIQUIDITY_K
        dynamic = max(Config.SURGE_ABS_FLOOR, dynamic)
        dynamic = min(dynamic, base_min * Config.SURGE_DYNAMIC_MAX_MULT)
        return dynamic

    def get_dynamic_pullback_params(self, now: float) -> dict:
        cache_ts = self._must_meta.get("_dp_cache_ts", 0.0)
        if (now - cache_ts) < 0.5:
            cached = self._must_meta.get("_dp_cache_val")
            if cached is not None:
                return cached
        out = {}
        if not Config.PB_DYN_ENABLED:
            out["blocked"] = False
            out["tier"] = "STATIC"
            out["liquidity_profile"] = 0.5
            out["amt_1m"] = self.get_1m_amt(now, seconds=60)
            out["breakout_amt_mult"] = Config.BREAKOUT_AMT_MULT
            out["rebound_amt_mult"] = Config.REBOUND_AMT_MULT
            out["pullback_drop_min"] = Config.PULLBACK_DROP_MIN_PCT
            out["pullback_drop_max"] = Config.PULLBACK_DROP_MAX_PCT
            out["rebound_min_pct"] = Config.REBOUND_MIN_PCT
            out["breakout_window"] = Config.PULLBACK_BREAKOUT_WINDOW
            # ★수정(v22.3.16-HOTFIX58): 정적 모드 ma_ratio 0.98 → 0.93 (단기 눌림 음봉 허용)
            out["ma_ratio"] = 0.93
            out["open_rate_min"] = Config.OPEN_RATE_MIN
            out["pullback_amt_shrink"] = Config.PULLBACK_AMT_SHRINK
            out["min_after_bars"] = Config.PULLBACK_MIN_AFTER_BARS
            out["min_recent_amt_5bars"] = Config.MIN_RECENT_AMT_5BARS
            self._must_meta["_dp_cache_ts"] = now
            self._must_meta["_dp_cache_val"] = out
            return out
        amt_1m = self.get_1m_amt(now, seconds=60)
        if amt_1m < Config.PB_DYN_HARD_FLOOR_AMT:
            out["blocked"] = True
            out["amt_1m"] = amt_1m
            self._must_meta["_dp_cache_ts"] = now
            self._must_meta["_dp_cache_val"] = out
            return out
        prof = self.get_liquidity_profile(now)
        out["blocked"] = False
        out["tier"] = f"DYN({prof:.2f})"
        out["liquidity_profile"] = prof
        out["amt_1m"] = amt_1m
        for key, (lo_v, hi_v) in Config.PB_DYN_ANCHORS.items():
            v = lo_v + (hi_v - lo_v) * prof
            if key in ("breakout_window", "min_after_bars"):
                v = int(round(v))
            out[key] = v
        abs_min = max(Config.PB_DYN_ABS_FLOOR, amt_1m * Config.PB_DYN_ABS_K)
        out["min_recent_amt_5bars"] = min(abs_min, Config.PB_DYN_ABS_CAP)
        self._must_meta["_dp_cache_ts"] = now
        self._must_meta["_dp_cache_val"] = out
        return out

    def get_1m_amt(self, now, seconds=60):
        return sum(a for ts, a in self.amt_history if ts >= now - seconds)

    def get_liquidity_profile(self, now: float) -> float:
        if not Config.PB_DYN_ENABLED:
            return 0.5
        amt_1m = self.get_1m_amt(now, seconds=60)
        if amt_1m <= 0:
            return 0.3
        lo = float(Config.PB_DYN_MIN_AMT_1M)
        hi = float(Config.PB_DYN_MAX_AMT_1M)
        amt = max(lo, min(hi, float(amt_1m)))
        return math.log(amt / lo) / math.log(hi / lo)


class DataManager:
    def __init__(self):
        self.stocks = {}

    def get(self, code):
        code = code[1:] if code.startswith("A") else code
        if code not in self.stocks:
            self.stocks[code] = Stock(code)
        return self.stocks[code]

    def items(self):
        return self.stocks.items()


class OrderManager:
    def __init__(self, kiwoom, account):
        self.k = kiwoom
        self.account = account
        self.order_num = 1
        self.order_map = {}

    def _get_screen(self, code):
        return str(1000 + (hash(code) % 900))

    def send(self, order_type, code, qty, price, origin_no=""):
        if not self.account:
            log.error(f"❌ 계좌번호 미설정: {code}")
            return -1
        screen = self._get_screen(code)
        condition = "03" if price == 0 else "00"
        ret = self.k.dynamicCall(
            "SendOrder(QString, QString, QString, int, QString, int, int, QString, QString)",
            [
                f"ORD_{self.order_num}",
                screen,
                self.account,
                order_type,
                code,
                qty,
                price,
                condition,
                origin_no,
            ],
        )
        direction = "buy" if order_type == 1 else "sell"
        if ret == 0:
            log.info(
                f"📤 주문전송 성공 {code} {qty}주 {'시장가' if price == 0 else f'@{price}'} ({direction}) (주문번호:{self.order_num})"
            )
        else:
            log.error(
                f"❌ 주문전송 실패 {code} ret={ret} 방향:{direction} 수량:{qty} 가격:{price}"
            )
        order_no = self.order_num
        self.order_map[order_no] = code
        self.order_num += 1
        return order_no if ret == 0 else ret

    def buy(self, code, qty, price):
        return self.send(1, code, qty, price)

    def sell(self, code, qty, price=0):
        return self.send(2, code, qty, price)

    def cancel(self, code, order_no, qty):
        if not self.account:
            log.error(f"❌ 계좌번호 미설정: {code}")
            return -1
        screen = self._get_screen(code)
        ret = self.k.dynamicCall(
            "SendOrder(QString, QString, QString, int, QString, int, int, QString, QString)",
            [
                f"CNL_{order_no}",
                screen,
                self.account,
                4,
                code,
                qty,
                0,
                "00",
                str(order_no),
            ],
        )
        if ret == 0:
            log.info(f"🗑 [주문취소] {code} 주문번호:{order_no} 취소 성공")
        else:
            log.error(f"❌ [주문취소실패] {code} 주문번호:{order_no} ret={ret}")
        return ret


@dataclass
class TickWindow:
    baseline_seconds: int = 120
    surge_seconds: int = 5
    min_baseline_ticks: int = 5
    fail_log_interval: float = 5.0
    ticks: deque = field(default_factory=deque)
    first_tick_ts: Optional[float] = field(default=None)

    def __post_init__(self):
        self._last_fail_log_time: float = 0.0

    def add_tick(self, ts: float, trade_value: float, strength: float, is_buy: bool):
        if self.first_tick_ts is None:
            self.first_tick_ts = ts
        self.ticks.append((ts, trade_value, strength, is_buy))
        cutoff = ts - self.baseline_seconds - self.surge_seconds
        while self.ticks and self.ticks[0][0] < cutoff:
            self.ticks.popleft()

    def _sum_value_range(self, start: float, end: float) -> float:
        return sum(v for t, v, _, _ in self.ticks if start <= t < end)

    def _sum_value_by_buy(self, start: float, end: float, is_buy: bool) -> float:
        return sum(v for t, v, _, b in self.ticks if start <= t < end and b == is_buy)

    def _count_range(self, start: float, end: float) -> int:
        return sum(1 for t, _, _, _ in self.ticks if start <= t < end)

    def _count_by_buy(self, start: float, end: float, is_buy: bool) -> int:
        return sum(1 for t, _, _, b in self.ticks if start <= t < end and b == is_buy)

    def _has_enough_baseline(self, ts: float) -> bool:
        if self.first_tick_ts is None:
            return False
        if ts - self.first_tick_ts < self.baseline_seconds:
            return False
        surge_start = ts - self.surge_seconds
        baseline_start = surge_start - self.baseline_seconds
        return self._count_range(baseline_start, surge_start) >= self.min_baseline_ticks

    def _strength_slope(self, ts: float, lookback_ticks: int = 3) -> float:
        recent = [(t, s) for t, _, s, _ in self.ticks if t >= ts - self.surge_seconds]
        if len(recent) < lookback_ticks:
            return 0.0
        return recent[-1][1] - recent[-lookback_ticks][1]

    def evaluate(
        self,
        ts: float,
        min_surge_value: float,
        surge_multiple: float,
        min_buy_ratio: float = 0.6,
        strength_slope_min: float = 15.0,
        stock_code: str = "",
        momentum_score: float = 0.0,
    ) -> Dict[str, Any]:
        surge_start = ts - self.surge_seconds
        surge_value = self._sum_value_range(surge_start, ts)
        surge_buy_value = self._sum_value_by_buy(surge_start, ts, True)
        surge_sell_value = self._sum_value_by_buy(surge_start, ts, False)
        surge_total_value = surge_buy_value + surge_sell_value
        surge_buy_count = self._count_by_buy(surge_start, ts, True)
        surge_sell_count = self._count_by_buy(surge_start, ts, False)
        surge_total_count = surge_buy_count + surge_sell_count
        baseline_start = surge_start - self.baseline_seconds
        baseline_value = self._sum_value_range(baseline_start, surge_start)
        baseline_per_sec = (
            baseline_value / self.baseline_seconds if self.baseline_seconds > 0 else 0
        )
        surge_per_sec = (
            surge_value / self.surge_seconds if self.surge_seconds > 0 else 0
        )
        ratio = (
            (surge_per_sec / baseline_per_sec) if baseline_per_sec > 0 else float("inf")
        )
        buy_ratio = (
            surge_buy_value / surge_total_value if surge_total_value > 0 else 0.5
        )
        avg_trade_value = (
            surge_value / surge_total_count if surge_total_count > 0 else 0
        )
        slope = self._strength_slope(ts)
        baseline_ready = self._has_enough_baseline(ts)
        MIN_TICK_COUNT = 3
        base_surge = (
            baseline_ready
            and surge_value >= min_surge_value
            and ratio >= surge_multiple
            and buy_ratio >= min_buy_ratio
            and surge_total_count >= MIN_TICK_COUNT
            and slope >= strength_slope_min
        )
        _lt = time.localtime(ts)
        _momentum_threshold = (
            Config.MOMENTUM_THRESHOLD_EARLY
            if (_lt.tm_hour, _lt.tm_min)
            < (Config.MOMENTUM_EARLY_END_HOUR, Config.MOMENTUM_EARLY_END_MIN)
            else Config.MOMENTUM_THRESHOLD_NORMAL
        )
        is_surge = base_surge and (momentum_score >= _momentum_threshold)
        return {
            "surge_value": surge_value,
            "surge_ratio": ratio,
            "buy_ratio": buy_ratio,
            "tick_count": surge_total_count,
            "avg_trade_value": avg_trade_value,
            "strength_slope": slope,
            "buy_count": surge_buy_count,
            "sell_count": surge_sell_count,
            "buy_value": surge_buy_value,
            "sell_value": surge_sell_value,
            "surge_per_sec": surge_per_sec,
            "baseline_per_sec": baseline_per_sec,
            "baseline_ready": baseline_ready,
            "is_surge": is_surge,
            "momentum_score": momentum_score,
        }


class SurgeEntryDetector:
    def __init__(
        self,
        min_surge_value=30_000_000,
        surge_multiple=3.0,
        min_buy_ratio=0.75,
        baseline_seconds=15,
        surge_seconds=5,
        min_baseline_ticks=5,
        strength_slope_min=0.3,
        force_min_avg_value=5_000_000,
        force_max_tick_count=8,
        force_min_buy_ratio=0.7,
        retail_max_avg_value=1_000_000,
        retail_min_tick_count=10,
        retail_min_buy_ratio=0.6,
    ):
        self.min_surge_value = min_surge_value
        self.surge_multiple = surge_multiple
        self.min_buy_ratio = min_buy_ratio
        self.baseline_seconds = baseline_seconds
        self.surge_seconds = surge_seconds
        self.min_baseline_ticks = min_baseline_ticks
        self.strength_slope_min = strength_slope_min
        self.force_min_avg_value = force_min_avg_value
        self.force_max_tick_count = force_max_tick_count
        self.force_min_buy_ratio = force_min_buy_ratio
        self.retail_max_avg_value = retail_max_avg_value
        self.retail_min_tick_count = retail_min_tick_count
        self.retail_min_buy_ratio = retail_min_buy_ratio
        self.windows: Dict[str, TickWindow] = {}
        self.fail_log_interval = Config.SURGE_FAIL_LOG_INTERVAL

    def _get_window(self, stock_code: str) -> TickWindow:
        if stock_code not in self.windows:
            self.windows[stock_code] = TickWindow(
                baseline_seconds=self.baseline_seconds,
                surge_seconds=self.surge_seconds,
                min_baseline_ticks=self.min_baseline_ticks,
                fail_log_interval=self.fail_log_interval,
            )
        return self.windows[stock_code]

    def on_tick(
        self,
        stock_code: str,
        trade_value: float,
        strength: float,
        is_buy: bool,
        ts: Optional[float] = None,
        momentum_score: float = 0.0,
        min_surge_value_override: Optional[float] = None,
    ) -> Dict[str, Any]:
        ts = ts if ts is not None else time.time()
        window = self._get_window(stock_code)
        window.add_tick(ts, trade_value, strength, is_buy)
        effective_min = (
            min_surge_value_override
            if min_surge_value_override is not None
            else self.min_surge_value
        )
        return window.evaluate(
            ts,
            min_surge_value=effective_min,
            surge_multiple=self.surge_multiple,
            min_buy_ratio=self.min_buy_ratio,
            strength_slope_min=self.strength_slope_min,
            stock_code=stock_code,
            momentum_score=momentum_score,
        )


class SurgeEntryIntegration:
    def __init__(
        self,
        detector: Optional[SurgeEntryDetector] = None,
        result_freshness_seconds: Optional[float] = None,
    ):
        self.detector = detector or SurgeEntryDetector()
        self._last_result: Dict[str, Dict] = {}
        self._last_result_ts: Dict[str, float] = {}
        self._cooldown: Dict[str, float] = {}
        self._cooldown_seconds = Config.SURGE_COOLDOWN_SECONDS
        self._result_freshness_seconds = (
            result_freshness_seconds
            if result_freshness_seconds is not None
            else self.detector.surge_seconds
        )

    def on_tick(
        self,
        code: str,
        price: int,
        volume: int,
        power: float,
        is_buy: bool,
        ts: float,
        stock=None,
    ) -> Optional[Dict]:
        if (
            code in self._cooldown
            and ts - self._cooldown[code] < self._cooldown_seconds
        ):
            return None
        trade_value = price * volume
        clean_code = code[1:] if code.startswith("A") else code
        momentum_score = 0.0
        if stock:
            momentum_score = stock.calculate_momentum_score()
        dynamic_min = None
        if stock is not None:
            try:
                dynamic_min = stock.get_dynamic_surge_min(
                    ts, self.detector.min_surge_value
                )
            except Exception:
                dynamic_min = None
        result = self.detector.on_tick(
            clean_code,
            trade_value,
            power,
            is_buy,
            ts,
            momentum_score,
            min_surge_value_override=dynamic_min,
        )
        self._last_result[clean_code] = result
        self._last_result_ts[clean_code] = ts
        if result.get("is_surge", False):
            self._cooldown[clean_code] = ts
            return result
        return None


class PullbackReboundDetector:
    def __init__(self, funnel=None):
        self._last_signal_ts: Dict[str, float] = {}
        self._last_reject_log_ts: Dict[str, float] = {}
        self.funnel = funnel if funnel is not None else FunnelStats()

    def _fn(self, code: str, reason: str):
        self.funnel.hit(reason, code)

    def _log_reject(self, code: str, msg: str, ts: float, interval: float = 60.0):
        if ts - self._last_reject_log_ts.get(code, 0.0) < interval:
            return
        self._last_reject_log_ts[code] = ts
        log.info(msg)

    def _bar_amt(self, bar) -> float:
        return float(bar["c"]) * float(bar["v"])

    def check(
        self,
        stock,
        current_price: float,
        ts: float,
        dp: Optional[Dict[str, Any]] = None,
    ) -> Optional[Dict[str, Any]]:
        bars = list(stock.ohlc_1m)
        if len(bars) < Config.PULLBACK_LOOKBACK_BARS + 1:
            self._fn(stock.code, "D01봉부족(<31)")
            return None
        if dp is None:
            dp = stock.get_dynamic_pullback_params(ts)
        if dp.get("blocked", False):
            self._fn(stock.code, "D02유동성차단")
            return None
        breakout_amt_mult_th = dp["breakout_amt_mult"]
        rebound_amt_mult_th = dp["rebound_amt_mult"]
        pullback_drop_min_th = dp["pullback_drop_min"]
        pullback_drop_max_th = dp["pullback_drop_max"]
        rebound_min_pct_th = dp["rebound_min_pct"]
        breakout_window_th = int(dp["breakout_window"])
        pullback_amt_shrink_th = dp["pullback_amt_shrink"]
        min_after_bars_th = int(dp["min_after_bars"])
        dyn_min_5bars_th = dp["min_recent_amt_5bars"]
        tier_label = dp.get("tier", "DYN")
        n = len(bars)
        scan_start = max(Config.PULLBACK_LOOKBACK_BARS, n - breakout_window_th)
        breakout_high = 0.0
        breakout_idx = -1
        if Config.PB_REQUIRE_NEW_HIGH:  # ★수정(v22.3.16-HOTFIX54): True 이면 아래 기존 로직 그대로
            for i in range(scan_start, n):
                prev_start = i - Config.PULLBACK_LOOKBACK_BARS
                if prev_start < 0:
                    continue
                prev_high = max(b["h"] for b in bars[prev_start:i])
                if bars[i]["c"] > prev_high and bars[i]["c"] > bars[i]["o"]:
                    if bars[i]["c"] > breakout_high:
                        breakout_high = bars[i]["c"]
                        breakout_idx = i
        else:
            # ★수정(v22.3.16-HOTFIX54): 큰 양봉 후보 = 진행봉 제외, 윈도우 내 양봉 중 몸통%가 가장 큰 봉 (신고가 돌파 불요)
            # ★수정(v22.3.16-HOTFIX58): 몸통/종가위치/윗꼬리 조건(D06~D08과 동일 기준)을 통과한 봉만 후보로 선정
            #   (기존: 몸통 최대 봉만 뽑은 뒤 D07/D08에서 탈락 → 조건을 통과하는 다른 큰 양봉이 있어도 놓침)
            best_body_pct = 0.0
            for i in range(scan_start, n - 1):
                cand = bars[i]
                if cand["o"] > 0 and cand["c"] > cand["o"]:
                    cand_body_pct = (cand["c"] - cand["o"]) / cand["o"] * 100.0
                    if cand_body_pct + 0.02 < Config.BREAKOUT_BODY_MIN_PCT:
                        continue
                    cand_range = cand["h"] - cand["l"]
                    if cand_range <= 0:
                        continue
                    if (cand["c"] - cand["l"]) / cand_range < Config.BREAKOUT_CLOSE_POSITION_MIN:
                        continue
                    cand_body = cand["c"] - cand["o"]
                    if (cand["h"] - cand["c"]) / cand_body > Config.BREAKOUT_UPPER_SHADOW_RATIO_MAX:
                        continue
                    if cand_body_pct > best_body_pct:
                        best_body_pct = cand_body_pct
                        breakout_high = cand["c"]
                        breakout_idx = i
        if breakout_high <= 0 or breakout_idx < 0:
            self._fn(stock.code, "D03돌파봉없음")
            return None
        if breakout_idx >= n - 1:
            self._fn(stock.code, "D04돌파봉=진행봉(눌림봉없음)")
            return None
        pre_start = max(0, breakout_idx - Config.PULLBACK_LOOKBACK_BARS)
        pre_bars = bars[pre_start:breakout_idx]
        if not pre_bars:
            self._fn(stock.code, "D05이전봉없음")
            return None
        pre_amt_avg = sum(self._bar_amt(b) for b in pre_bars) / len(pre_bars)
        breakout_amt = self._bar_amt(bars[breakout_idx])
        breakout_bar = bars[breakout_idx]
        if breakout_bar["o"] > 0:
            body_pct = (
                (breakout_bar["c"] - breakout_bar["o"]) / breakout_bar["o"] * 100.0
            )
            if body_pct + 0.02 < Config.BREAKOUT_BODY_MIN_PCT:
                self._log_reject(
                    stock.code,
                    f"🔎 [PB몸통부족] {stock.code} 몸통:{body_pct:.2f}% < {Config.BREAKOUT_BODY_MIN_PCT:.2f}%",
                    ts,
                )
                self._fn(stock.code, "D06몸통부족(<1.3%)")  # ★수정(v22.3.16-HOTFIX53): 라벨만 1.3% 로 표기 일치
                return None
        else:
            self._fn(stock.code, "D06몸통부족(<1.3%)")  # ★수정(v22.3.16-HOTFIX53): 라벨만 1.3% 로 표기 일치
            return None
        bar_range = breakout_bar["h"] - breakout_bar["l"]
        if bar_range > 0:
            close_position = (breakout_bar["c"] - breakout_bar["l"]) / bar_range
            if close_position < Config.BREAKOUT_CLOSE_POSITION_MIN:
                self._log_reject(
                    stock.code,
                    f"🔎 [PB종가위치부족] {stock.code} 종가위치:{close_position:.2f} < {Config.BREAKOUT_CLOSE_POSITION_MIN:.2f}",
                    ts,
                )
                self._fn(stock.code, "D07종가위치부족")
                return None
        body_size = breakout_bar["c"] - breakout_bar["o"]
        if body_size > 0:
            upper_shadow = breakout_bar["h"] - breakout_bar["c"]
            upper_shadow_ratio = upper_shadow / body_size
            if upper_shadow_ratio > Config.BREAKOUT_UPPER_SHADOW_RATIO_MAX:
                self._log_reject(
                    stock.code,
                    f"🔎 [PB윗꼬리과다] {stock.code} 윗꼬리비율:{upper_shadow_ratio:.2f} > {Config.BREAKOUT_UPPER_SHADOW_RATIO_MAX:.2f}",
                    ts,
                )
                self._fn(stock.code, "D08윗꼬리과다")
                return None
        if pre_amt_avg <= 0:
            self._fn(stock.code, "D09대금0(이전/돌파/눌림)")
            return None
        breakout_mult = breakout_amt / pre_amt_avg
        if breakout_mult < breakout_amt_mult_th:
            self._log_reject(
                stock.code,
                f"🔎 [PB거래량부족] {stock.code} 배율:{breakout_mult:.2f}x < {breakout_amt_mult_th:.2f}x",
                ts,
            )
            self._fn(stock.code, "D10돌파거래량부족")
            return None
        after = bars[breakout_idx + 1 :]
        if not after or len(after) < min_after_bars_th:
            self._fn(stock.code, "D11눌림봉수부족")
            return None
        bars_since_breakout = len(after)
        pullback_low = min(b["l"] for b in after)
        pullback_pct = (breakout_high - pullback_low) / breakout_high * 100.0
        if pullback_pct + 0.02 < pullback_drop_min_th:
            self._log_reject(
                stock.code,
                f"🔎 [PB눌림부족] {stock.code} 눌림:{pullback_pct:.2f}% < {pullback_drop_min_th:.2f}%",
                ts,
            )
            self._fn(stock.code, "D12눌림부족(<0.7%)")  # ★수정(v22.3.16-HOTFIX58): 라벨만 0.7% 로 표기 일치
            return None
        if pullback_pct > pullback_drop_max_th:
            self._log_reject(
                stock.code,
                f"🔎 [PB눌림과다] {stock.code} 눌림:{pullback_pct:.2f}% > {pullback_drop_max_th:.2f}%",
                ts,
            )
            self._fn(stock.code, "D13눌림과다(>3.0%)")
            return None
        recent_low = min(b["l"] for b in after[-min_after_bars_th:])
        if recent_low <= pullback_low * Config.PULLBACK_LOW_STABLE_RATIO:
            self._log_reject(
                stock.code,
                f"🔎 [PB저점불안정] {stock.code} 최근저점:{recent_low:,.0f} ≤ 눌림저점:{pullback_low:,.0f}",
                ts,
            )
            self._fn(stock.code, "D14저점불안정")
            return None
        pullback_amt_avg = sum(self._bar_amt(b) for b in after) / len(after)
        if breakout_amt <= 0:
            self._fn(stock.code, "D09대금0(이전/돌파/눌림)")
            return None
        pullback_amt_ratio = pullback_amt_avg / breakout_amt
        if pullback_amt_ratio > pullback_amt_shrink_th:
            self._log_reject(
                stock.code,
                f"🔎 [PB눌림거래량과다] {stock.code} 눌림거래량비:{pullback_amt_ratio:.2f} > {pullback_amt_shrink_th:.2f}",
                ts,
            )
            self._fn(stock.code, "D15눌림거래량과다")
            return None
        rebound_min_effective = max(rebound_min_pct_th, Config.PB_REBOUND_MIN_HARD)
        rebound_pct = (current_price - pullback_low) / pullback_low * 100.0
        if rebound_pct + 0.02 < rebound_min_effective:
            if Config.PB_LOG_REJECT:
                self._log_reject(
                    stock.code,
                    f"⏸ [눌림반등-반등부족] {stock.code} 반등:{rebound_pct:.2f}% < {rebound_min_effective:.2f}%",
                    ts,
                )
            self._fn(stock.code, "D16반등부족")
            return None
        dynamic_rebound_max = Config.PB_REBOUND_MAX_HARD + min(
            2.0, bars_since_breakout * 0.2
        )
        if rebound_pct > dynamic_rebound_max:
            if Config.PB_LOG_REJECT:
                self._log_reject(
                    stock.code,
                    f"⛔ [눌림반등-너무늦음] {stock.code} 반등:{rebound_pct:.2f}% > {dynamic_rebound_max:.2f}%",
                    ts,
                )
            self._fn(stock.code, "D17반등너무늦음")
            return None
        recent_amt = sum(self._bar_amt(b) for b in bars[-2:]) / 2.0
        if pullback_amt_avg <= 0:
            self._fn(stock.code, "D09대금0(이전/돌파/눌림)")
            return None
        rebound_mult = recent_amt / pullback_amt_avg
        if rebound_mult < rebound_amt_mult_th:
            self._log_reject(
                stock.code,
                f"🔎 [PB반등거래량부족] {stock.code} 배율:{rebound_mult:.2f}x < {rebound_amt_mult_th:.2f}x",
                ts,
            )
            self._fn(stock.code, "D18반등거래량부족")
            return None
        slope_amts = None
        if Config.PB_SLOPE_ENABLED:
            is_accelerating, slope_amts = stock.get_buy_amt_slope(
                ts,
                interval=Config.PB_SLOPE_INTERVAL_SEC,
                buckets=Config.PB_SLOPE_BUCKETS,
                min_recent_amt=Config.PB_SLOPE_MIN_RECENT_AMT,
            )
            if not is_accelerating:
                self._log_reject(
                    stock.code,
                    f"🔎 [PB매수세가속도부족] {stock.code} 최근 {Config.PB_SLOPE_INTERVAL_SEC * Config.PB_SLOPE_BUCKETS:.0f}초 매수금액(과거→최근):"
                    f"{[int(x) for x in slope_amts]} (3버킷 strict 증가 + 최근 ≥ {Config.PB_SLOPE_MIN_RECENT_AMT:,.0f} 필요)",
                    ts,
                )
                self._fn(stock.code, "D19매수세가속도부족")
                return None
        recent5_amt = sum(self._bar_amt(b) for b in bars[-5:]) / min(5, len(bars))
        if recent5_amt < dyn_min_5bars_th:
            self._log_reject(
                stock.code,
                f"🔎 [PB5봉대금부족] {stock.code} 5봉평균:{recent5_amt:,.0f} < {dyn_min_5bars_th:,.0f}",
                ts,
            )
            self._fn(stock.code, "D20_5봉대금부족(<30M)")
            return None
        if (
            ts - self._last_signal_ts.get(stock.code, 0.0)
            < Config.PULLBACK_COOLDOWN_SECONDS
        ):
            self._fn(stock.code, "D21쿨다운중")
            return None
        self._last_signal_ts[stock.code] = ts
        self._fn(stock.code, "D99눌림신호통과")
        return {
            "breakout_high": breakout_high,
            "pullback_low": pullback_low,
            "pullback_pct": pullback_pct,
            "rebound_pct": rebound_pct,
            "rebound_max_pct": dynamic_rebound_max,  # ★수정(v22.3.16-HOTFIX58): C3 가 D17 과 같은 상한을 쓰도록 신호에 포함
            "breakout_amt_mult": breakout_mult,
            "pullback_amt_ratio": pullback_amt_ratio,
            "rebound_amt_mult": rebound_mult,
            "recent5_amt": recent5_amt,
            "bars_since_breakout": bars_since_breakout,
            "tier": tier_label,
            "liquidity_profile": dp.get("liquidity_profile", 0.5),
            "amt_1m": dp.get("amt_1m", 0),
            "ma_ratio": dp["ma_ratio"],
            "open_rate_min": dp["open_rate_min"],
            "dynamic_min_5bars": dyn_min_5bars_th,
            "buy_slope_amts": slope_amts,
        }


class ConsolidationBreakoutDetector:
    def __init__(self):
        self._last_signal_ts: Dict[str, float] = {}

    def _bar_amt(self, bar) -> float:
        return float(bar["c"]) * float(bar["v"])

    def check(
        self,
        stock,
        current_price: float,
        ts: float,
        dp: Optional[Dict[str, Any]] = None,
    ) -> Optional[Dict[str, Any]]:
        bars = list(stock.ohlc_1m)
        if len(bars) < Config.CONSOL_LOOKBACK_BARS + 5:
            return None
        box_bars = bars[-(Config.CONSOL_LOOKBACK_BARS + 1) : -1]
        if len(box_bars) < Config.CONSOL_MIN_BARS:
            return None
        box_high = max(b["h"] for b in box_bars)
        box_low = min(b["l"] for b in box_bars)
        if box_low <= 0:
            return None
        box_range_pct = (box_high - box_low) / box_low * 100.0
        if box_range_pct > Config.CONSOL_RANGE_MAX_PCT:
            return None
        prev_bars = bars[
            -(2 * Config.CONSOL_LOOKBACK_BARS + 1) : -(Config.CONSOL_LOOKBACK_BARS + 1)
        ]
        if len(prev_bars) < 5:
            return None
        box_amt_avg = sum(self._bar_amt(b) for b in box_bars) / len(box_bars)
        prev_amt_avg = sum(self._bar_amt(b) for b in prev_bars) / len(prev_bars)
        if prev_amt_avg <= 0:
            return None
        dryup_ratio = box_amt_avg / prev_amt_avg
        if dryup_ratio > Config.CONSOL_DRYUP_RATIO:
            return None
        breakout_start = box_high * (1 + Config.CONSOL_BREAKOUT_PCT / 100.0)
        breakout_max = box_high * (1 + Config.CONSOL_MAX_GAIN_PCT / 100.0)
        if current_price < breakout_start or current_price > breakout_max:
            return None
        recent2_amt = sum(self._bar_amt(b) for b in bars[-2:]) / 2.0
        if box_amt_avg <= 0:
            return None
        breakout_mult = recent2_amt / box_amt_avg
        if breakout_mult < Config.CONSOL_BREAKOUT_AMT_MULT:
            return None
        if (
            ts - self._last_signal_ts.get(stock.code, 0.0)
            < Config.CONSOL_COOLDOWN_SECONDS
        ):
            return None
        self._last_signal_ts[stock.code] = ts
        return {
            "box_high": box_high,
            "box_low": box_low,
            "box_range_pct": box_range_pct,
            "dryup_ratio": dryup_ratio,
            "breakout_mult": breakout_mult,
            "breakout_gain_pct": (current_price - box_high) / box_high * 100.0,
        }


class Engine:
    def __init__(self, kiwoom, account=None):
        self.k = kiwoom
        self.account = account
        self.funnel = FunnelStats()
        self.pullback_detector = PullbackReboundDetector(self.funnel)
        self.consol_detector = ConsolidationBreakoutDetector()
        self._last_funnel_print = time.time()
        self.failed_codes = set()
        self._failed_time = {}
        self.portfolio = {}
        self.market_open_epoch = None
        self._condition_codes = set()
        self._active_watch = set()
        self._exit_grace = {}
        self.open_price_cache = {}
        self._open_price_retry_queue = deque()
        self._open_price_retry_count = {}
        self._open_price_requesting = False
        self._last_open_price_retry_time = 0.0
        self.stats = {
            "total_trades": 0,
            "total_profit_krw": 0,
            "wins": 0,
            "losses": 0,
            "pnl": 0.0,
            "win_sum": 0.0,
            "loss_sum": 0.0,
            "max_profit": -9999.0,
            "max_loss": 9999.0,
        }
        self.prev_close_cache = {}
        self.data = DataManager()
        self.order = OrderManager(kiwoom, account)
        self.pending_orders = {}
        self._last_process = 0
        self._processed_total = 0
        self._last_buy_order_time = 0
        self._heartbeat_count = 0
        self.daily_order_count = 0
        self.daily_order_date = datetime.now().date()
        self._init_req_queue = deque()
        self._init_req_requesting = False
        self._init_req_time = 0
        self._init_req_retry = {}
        self._init_req_requesting_codes = set()
        self._prev_close_request_queue = deque()
        self._prev_close_requesting = False
        self._prev_close_retry = {}
        self._last_tr_request_time = 0
        self._tr_failure_count = 0
        self._tr_backoff_until = 0
        self.bought_codes = set()
        self._portfolio_synced = False
        self._screen_counter = 0
        self._last_sync_time = 0
        self._daily_stats_logged = False
        self.realtime_condition_active = False
        self._reentry_cooldown = {}
        self._pb_pending = {}
        self._seq_pending = {}  # ★수정(v22.3.19-HOTFIX62)
        self._seq_done = {}  # ★수정(v22.3.19-HOTFIX62)
        self._last_any_tick_ts = 0.0
        self._last_tick_watchdog_ts = 0.0
        self._last_usb_backup_time = 0.0
        self._last_usb_no_drive_warn = 0.0
        self._hts_selling_codes = set()
        self._emergency_exit_attempts = {}
        self._loss_blocked_codes = set()
        StateManager.load(self)
        if self.daily_order_date != datetime.now().date():
            self._reset_daily_order_count()
            self.save()
            log.info(f"📅 [전일상태초기화] 재매수금지 초기화")

    def _get_next_screen(self):
        self._screen_counter += 1
        return str(2000 + (self._screen_counter % 100))

    def update_account(self, account):
        if account:
            self.account = account
            self.order.account = account
            log.info(f"✅ 계좌 설정: {account}")

    def is_buy_time(self):
        now = time.localtime()
        current = (now.tm_hour, now.tm_min)
        return (
            (Config.BUY_START_HOUR, Config.BUY_START_MIN)
            <= current
            < (Config.BUY_END_HOUR, Config.BUY_END_MIN)
        )

    def is_market_open(self):
        now = time.localtime()
        h, m = now.tm_hour, now.tm_min
        if h < 9 or h > 15:
            return False
        if h == 15 and m >= 30:
            return False
        return True

    def is_after_market(self):
        now = time.localtime()
        return (now.tm_hour == 15 and now.tm_min >= 30) or now.tm_hour > 15

    def save(self):
        StateManager.save(self)

    def _reset_daily_order_count(self):
        today = datetime.now().date()
        if today != self.daily_order_date:
            self.daily_order_count = 0
            self.daily_order_date = today
            self.bought_codes.clear()
            self._hts_selling_codes.clear()
            self._loss_blocked_codes.clear()
            self._seq_pending.clear()  # ★수정(v22.3.19-HOTFIX62)
            self._seq_done.clear()  # ★수정(v22.3.19-HOTFIX62)
            self.order.order_map.clear()
            self.prev_close_cache.clear()
            self.stats = {
                "total_trades": 0,
                "total_profit_krw": 0,
                "wins": 0,
                "losses": 0,
                "pnl": 0.0,
                "win_sum": 0.0,
                "loss_sum": 0.0,
                "max_profit": -9999.0,
                "max_loss": 9999.0,
            }
            self._daily_stats_logged = False

    def _can_send_buy_order(self, now):
        if now - self._last_buy_order_time < Config.ORDER_INTERVAL:
            return False
        self._last_buy_order_time = now
        return True

    def _can_send_order(self):
        self._reset_daily_order_count()
        if self.daily_order_count >= Config.MAX_DAILY_ORDERS:
            log.warning(
                f"⛔ [주문제한] 일일 최대 주문 횟수({Config.MAX_DAILY_ORDERS}) 도달"
            )
            return False
        return True

    def _can_fire_tr(self):
        now = time.time()
        return now >= self._tr_backoff_until and (
            now - self._last_tr_request_time >= Config.TR_REQUEST_INTERVAL
        )

    def _mark_tr_fired(self):
        self._last_tr_request_time = time.time()

    def _tr_failure(self):
        self._tr_failure_count += 1
        if self._tr_failure_count > 10:
            self._tr_backoff_until = time.time() + 5
            self._tr_failure_count = 0
            log.warning("⚠ TR 요청 과부하 감지, 5초 대기")

    def _tr_success(self):
        self._tr_failure_count = 0

    def sync_portfolio_with_account(self):
        log.info("🔍 [잔고조회] 시작...")
        if not self.account:
            return
        try:
            self.k.dynamicCall(
                "SetInputValue(QString, QString)", "계좌번호", self.account
            )
            self.k.dynamicCall("SetInputValue(QString, QString)", "비밀번호", "")
            self.k.dynamicCall(
                "SetInputValue(QString, QString)", "비밀번호입력매체구분", "00"
            )
            self.k.dynamicCall("SetInputValue(QString, QString)", "조회구분", "2")
            ret = self.k.dynamicCall(
                "CommRqData(QString, QString, int, QString)",
                "잔고조회",
                "opw00018",
                0,
                "2003",
            )
            if ret != 0:
                log.error(f"❌ 잔고조회 요청 실패: ret={ret}")
        except Exception as e:
            log.error(f"❌ 잔고조회 요청 예외: {e}")

    def _auto_sync(self):
        now = time.time()
        if now - self._last_sync_time >= Config.AUTO_SYNC_INTERVAL:
            self._last_sync_time = now
            self.sync_portfolio_with_account()

    def set_conditions(self, codes):
        self._condition_codes = codes
        self._refresh_active()
        for code in codes:
            if (
                code not in self.prev_close_cache
                and code not in self._prev_close_request_queue
                and code not in self.failed_codes
            ):
                self._prev_close_request_queue.append(code)
            if code in self.failed_codes or code in self._init_req_queue:
                continue
            existing = self.data.stocks.get(code)
            if existing is not None and existing._init_done:
                continue
            self._init_req_queue.append(code)

    def add_condition(self, code):
        self._condition_codes.add(code)
        self._exit_grace.pop(code, None)
        self._refresh_active()
        if code in self.failed_codes:
            if time.time() - self._failed_time.get(code, 0) > 300:
                self.failed_codes.remove(code)
                self._failed_time.pop(code, None)
                log.info(f"🔄 [실패복구] {code} 재요청")
        if (
            code not in self.prev_close_cache
            and code not in self._prev_close_request_queue
            and code not in self.failed_codes
        ):
            self._prev_close_request_queue.append(code)
        if code in self.failed_codes or code in self._init_req_queue:
            return
        existing = self.data.stocks.get(code)
        if existing is not None and existing._init_done:
            return
        self._init_req_queue.append(code)

    def remove_condition(self, code):
        self._condition_codes.discard(code)
        self._exit_grace[code] = time.time()

    def _request_init_bars(self, code):
        if (
            self.is_after_market()
            or self._init_req_requesting
            or not code
            or code in self.failed_codes
        ):
            return
        if code in self._init_req_requesting_codes:
            return
        if not self._can_fire_tr():
            self._init_req_queue.appendleft(code)
            return
        self._init_req_requesting = True
        self._init_req_requesting_codes.add(code)
        self._init_req_time = time.time()
        self._mark_tr_fired()
        screen_no = self._get_next_screen()
        try:
            self.k.dynamicCall("SetInputValue(QString, QString)", "종목코드", code)
            self.k.dynamicCall("SetInputValue(QString, QString)", "틱범위", "1")
            self.k.dynamicCall("SetInputValue(QString, QString)", "수정주가구분", "1")
            self.k.dynamicCall(
                "SetInputValue(QString, QString)",
                "기준일자",
                datetime.now().strftime("%Y%m%d"),
            )
            ret = self.k.dynamicCall(
                "CommRqData(QString, QString, int, QString)",
                f"초기봉_{code}",
                "opt10080",
                0,
                screen_no,
            )
            if ret != 0:
                self._init_req_requesting = False
                self._init_req_requesting_codes.discard(code)
                self._tr_failure()
                self._retry_init_request(code)
        except Exception:
            self._init_req_requesting = False
            self._init_req_requesting_codes.discard(code)
            self._tr_failure()
            self._retry_init_request(code)

    def _retry_init_request(self, code):
        cnt = self._init_req_retry.get(code, 0) + 1
        self._init_req_retry[code] = cnt
        if cnt > Config.TR_MAX_RETRY:
            self._init_req_retry.pop(code, None)
            self.failed_codes.add(code)
            self._failed_time[code] = time.time()
            return
        self._init_req_queue.append(code)

    def _process_init_queue(self):
        if self.is_after_market():
            return
        if (
            self._init_req_requesting
            and time.time() - self._init_req_time > Config.TR_REQ_TIMEOUT
        ):
            for pending_code in list(self._init_req_requesting_codes):
                if (
                    pending_code not in self._init_req_queue
                    and pending_code not in self.failed_codes
                ):
                    self._init_req_queue.append(pending_code)
            self._init_req_requesting = False
            self._init_req_requesting_codes.clear()
            self._tr_failure()
        if (
            self._init_req_requesting
            or not self._init_req_queue
            or not self._can_fire_tr()
        ):
            return
        priority, other = [], []
        for code in self._init_req_queue:
            if code not in self.prev_close_cache:
                priority.append(code)
            else:
                other.append(code)
        self._init_req_queue.clear()
        self._init_req_queue.extend(priority + other)
        code = self._init_req_queue.popleft()
        if code in self.failed_codes:
            return
        stock = self.data.get(code)
        if stock._init_done:
            return
        self._request_init_bars(code)

    def _process_prev_close_queue(self):
        if (
            self._prev_close_requesting
            or not self._prev_close_request_queue
            or not self._can_fire_tr()
        ):
            return
        while self._prev_close_request_queue:
            code = self._prev_close_request_queue.popleft()
            if code in self.failed_codes or code in self.prev_close_cache:
                continue
            self.request_prev_close(code)
            break

    def request_prev_close(self, code, force=False):
        if not force and code in self.prev_close_cache:
            if (
                time.time() - self.prev_close_cache[code][1]
                < Config.PREV_CLOSE_CACHE_TTL
            ):
                self._prev_close_requesting = False
                return
        if self._prev_close_requesting or not code or code in self.failed_codes:
            return
        if not self._can_fire_tr():
            # ★수정(HOTFIX51): force도 죽은 큐가 아닌 _prev_close_request_queue에 쌓고 중복 방지
            if code not in self._prev_close_request_queue:
                self._prev_close_request_queue.appendleft(code)
            return
        self._prev_close_requesting = True
        self._mark_tr_fired()
        screen_no = self._get_next_screen()
        try:
            self.k.dynamicCall("SetInputValue(QString, QString)", "종목코드", code)
            ret = self.k.dynamicCall(
                "CommRqData(QString, QString, int, QString)",
                f"전일종가_{code}",
                "opt10001",
                0,
                screen_no,
            )
            if ret != 0:
                self._prev_close_requesting = False
                self._tr_failure()
                # ★수정(HOTFIX51): force도 _prev_close_request_queue 사용
                if force:
                    if code not in self._prev_close_request_queue:
                        self._prev_close_request_queue.append(code)
                else:
                    self._retry_prev_close_request(code)
        except Exception:
            self._prev_close_requesting = False
            self._tr_failure()
            # ★수정(HOTFIX51): force도 _prev_close_request_queue 사용
            if force:
                if code not in self._prev_close_request_queue:
                    self._prev_close_request_queue.append(code)
            else:
                self._retry_prev_close_request(code)

    def _retry_prev_close_request(self, code):
        cnt = self._prev_close_retry.get(code, 0) + 1
        self._prev_close_retry[code] = cnt
        if cnt > Config.TR_MAX_RETRY:
            self._prev_close_retry.pop(code, None)
            return
        self._prev_close_request_queue.append(code)

    def on_receive_tr_data(self, screen, rqname, trcode, record, next):
        if rqname == "잔고조회":
            account_codes = set()
            try:
                cnt = self.k.dynamicCall(
                    "GetRepeatCnt(QString, QString)", trcode, rqname
                )
                added, updated, protected = 0, 0, 0
                for i in range(cnt):
                    code = self.k.dynamicCall(
                        "GetCommData(QString, QString, int, QString)",
                        trcode,
                        rqname,
                        i,
                        "종목번호",
                    ).strip()
                    if code.startswith("A"):
                        code = code[1:]
                    qty = safe_int(
                        self.k.dynamicCall(
                            "GetCommData(QString, QString, int, QString)",
                            trcode,
                            rqname,
                            i,
                            "보유수량",
                        )
                    )
                    price = safe_int(
                        self.k.dynamicCall(
                            "GetCommData(QString, QString, int, QString)",
                            trcode,
                            rqname,
                            i,
                            "매입단가",
                        )
                    )
                    if price == 0:
                        price = safe_int(
                            self.k.dynamicCall(
                                "GetCommData(QString, QString, int, QString)",
                                trcode,
                                rqname,
                                i,
                                "매입가",
                            )
                        )
                    if qty > 0:
                        account_codes.add(code)
                        if code in self._hts_selling_codes:
                            protected += 1
                            continue
                        if code in self.portfolio:
                            pos = self.portfolio[code]
                            if (
                                pos.is_selling
                                or code in self.pending_orders
                                or (time.time() - pos.entry_time < 10)
                            ):
                                protected += 1
                            else:
                                pos.total_qty, pos.avg_price = qty, price
                                pos.entries = [(price, qty)]
                                pos.is_selling = False
                                updated += 1
                        else:
                            pos = Position(code)
                            pos.total_qty, pos.avg_price = qty, price
                            pos.entries = [(price, qty)]
                            pos.entry_time = time.time()
                            self.portfolio[code] = pos
                            added += 1
                        self.bought_codes.add(code)
                removed = 0
                for code in list(self.portfolio.keys()):
                    if code not in account_codes:
                        if code in self._hts_selling_codes:
                            self._hts_selling_codes.discard(code)
                            continue
                        pos = self.portfolio[code]
                        if (
                            pos.is_selling
                            or code in self.pending_orders
                            or (time.time() - pos.entry_time < 120)
                        ):
                            continue
                        del self.portfolio[code]
                        removed += 1
                for code in list(self._hts_selling_codes):
                    if code not in account_codes:
                        self._hts_selling_codes.discard(code)
                self._portfolio_synced = True
                self.save()
            except Exception as e:
                log.error(f"⚠ [잔고조회오류] {e}")
            return
        if rqname.startswith("전일종가_"):
            code = rqname.replace("전일종가_", "")
            self._prev_close_requesting = False
            try:
                base = self.k.dynamicCall(
                    "GetCommData(QString, QString, int, QString)",
                    trcode,
                    rqname,
                    0,
                    "기준가",
                ).strip()
                cur = self.k.dynamicCall(
                    "GetCommData(QString, QString, int, QString)",
                    trcode,
                    rqname,
                    0,
                    "현재가",
                ).strip()
                close = self.k.dynamicCall(
                    "GetCommData(QString, QString, int, QString)",
                    trcode,
                    rqname,
                    0,
                    "종가",
                ).strip()
                upper_raw = self.k.dynamicCall(
                    "GetCommData(QString, QString, int, QString)",
                    trcode,
                    rqname,
                    0,
                    "상한가",
                ).strip()
                prev_close = clean_price(base) or clean_price(cur) or clean_price(close)
                if prev_close > 0:
                    self.prev_close_cache[code] = (prev_close, time.time())
                    self._prev_close_retry.pop(code, None)
                    self._tr_success()
                else:
                    self._tr_failure()
                    self._retry_prev_close_request(code)
                upper = clean_price(upper_raw)
                if upper > 0:
                    self.data.get(code).upper_limit = upper
            except Exception:
                self._tr_failure()
                self._retry_prev_close_request(code)
            finally:
                self._process_prev_close_queue()
            return
        if rqname.startswith("초기봉_"):
            code = rqname.replace("초기봉_", "")
            self._init_req_requesting = False
            self._init_req_requesting_codes.discard(code)
            if code in self.failed_codes:
                return
            try:
                cnt = self.k.dynamicCall(
                    "GetRepeatCnt(QString, QString)", trcode, rqname
                )
                if cnt > 0:
                    bars = []
                    for i in range(cnt):
                        open_p = safe_int(
                            self.k.dynamicCall(
                                "GetCommData(QString, QString, int, QString)",
                                trcode,
                                rqname,
                                i,
                                "시가",
                            )
                        )
                        high_p = safe_int(
                            self.k.dynamicCall(
                                "GetCommData(QString, QString, int, QString)",
                                trcode,
                                rqname,
                                i,
                                "고가",
                            )
                        )
                        low_p = safe_int(
                            self.k.dynamicCall(
                                "GetCommData(QString, QString, int, QString)",
                                trcode,
                                rqname,
                                i,
                                "저가",
                            )
                        )
                        close_p = safe_int(
                            self.k.dynamicCall(
                                "GetCommData(QString, QString, int, QString)",
                                trcode,
                                rqname,
                                i,
                                "현재가",
                            )
                        )
                        volume = safe_int(
                            self.k.dynamicCall(
                                "GetCommData(QString, QString, int, QString)",
                                trcode,
                                rqname,
                                i,
                                "거래량",
                            )
                        )
                        if open_p > 0 and high_p > 0 and low_p > 0:
                            bars.append(
                                {
                                    "open": open_p,
                                    "high": high_p,
                                    "low": low_p,
                                    "close": close_p if close_p else open_p,
                                    "volume": volume if volume > 0 else 1,
                                }
                            )
                    if bars:
                        bars_newest = bars[: Config.INIT_BARS_1M]
                        bars_newest.reverse()
                        self.data.get(code).load_initial_bars(bars_newest)
                        self._init_req_retry.pop(code, None)
                        self._tr_success()
                    else:
                        self._tr_failure()
                        self._retry_init_request(code)
                else:
                    self._tr_failure()
                    self._retry_init_request(code)
            except Exception:
                self._tr_failure()
                self._retry_init_request(code)
            finally:
                self._process_init_queue()
            return

    def on_tick(self, code, ts, price, delta_vol, power, delta_amt, is_buy):
        code = code[1:] if code.startswith("A") else code
        stock = self.data.get(code)
        stock.add_tick(ts, price, delta_vol, power, delta_amt)
        stock.add_power(power)
        stock.update_amt_history(ts, delta_amt, is_buy)
        stock.last_tick_ts = ts
        stock._last_power = power
        self._last_any_tick_ts = time.time()

    def on_quote(self, code, ask, bid):
        code = code[1:] if code.startswith("A") else code
        stock = self.data.get(code)
        stock.ask_price = ask
        stock.bid_price = bid

    def on_chejan(self, gubun, fid_list):
        try:
            order_no_str = self.k.dynamicCall("GetChejanData(int)", 9203).strip()
            if not order_no_str:
                return
            code = self.k.dynamicCall("GetChejanData(int)", 9001).strip()
            if code.startswith("A"):
                code = code[1:]
            status_raw = self.k.dynamicCall("GetChejanData(int)", 913).strip()
            gubun_maesu_raw = self.k.dynamicCall("GetChejanData(int)", 907).strip()
            is_buy_order = gubun_maesu_raw == "2"
            is_filled = status_raw in ("2", "3") or "체결" in status_raw
            qty = safe_int(self.k.dynamicCall("GetChejanData(int)", 911))
            price = safe_int(self.k.dynamicCall("GetChejanData(int)", 910))
            unit_qty = safe_int(self.k.dynamicCall("GetChejanData(int)", 915))
            unit_price = safe_int(self.k.dynamicCall("GetChejanData(int)", 914))
            if unit_qty > 0 and unit_price > 0:
                qty, price = unit_qty, unit_price
            if status_raw in ("1", "3", "접수", "확인"):
                broker_order_no = self.k.dynamicCall("GetChejanData(int)", 9203).strip()
                if broker_order_no and is_buy_order and code in self.pending_orders:
                    self.pending_orders[code]["broker_order_no"] = broker_order_no
                if broker_order_no and not is_buy_order:
                    pos = self.portfolio.get(code)
                    if pos and pos.is_selling and not pos.exit_order_no:
                        pos.exit_order_no = broker_order_no
                return
            if is_filled and qty > 0 and price > 0:
                if is_buy_order:
                    self.on_fill_buy(code, price, qty)
                else:
                    pos = self.portfolio.get(code)
                    if pos and pos.avg_price > 0:
                        profit_rate = (price - pos.avg_price) / pos.avg_price * 100.0
                        if profit_rate < 0:
                            self._loss_blocked_codes.add(code)
                            log.warning(
                                f"🔒 [손실매도-재매수차단] {code} {profit_rate:+.2f}% (매입:{pos.avg_price:,.0f} → 매도:{price:,.0f}) → 오늘 재매수 금지"
                            )
                    log.info(
                        f"📉 [HTS매도체결감지] {code} {qty}주 @{price} → 포트폴리오에서 제거"
                    )
                    self._hts_selling_codes.add(code)
                    if code in self.portfolio:
                        del self.portfolio[code]
                        self._emergency_exit_attempts.pop(code, None)
                        self.save()
                return
            if status_raw in ("4", "5", "거부", "취소"):
                if not is_buy_order:
                    log.warning(f"⚠ [HTS매도주문 취소/거부] {code}")
                    self._hts_selling_codes.discard(code)
                    pos = self.portfolio.get(code)
                    if pos:
                        pos.is_selling = False
                else:
                    log.error(f"🚫 [매수주문 거부/취소] {code}")
                    self.pending_orders.pop(code, None)
                    self.bought_codes.discard(code)
                return
        except Exception:
            pass

    def on_fill_buy(self, code, price, qty):
        pending = self.pending_orders.get(code)
        if pending:
            pending["last_fill_ts"] = time.time()
            filled_qty = pending.get("filled_qty", 0) + qty
            pending["filled_qty"] = filled_qty
            target_qty = pending.get("qty", 0)
            if code in self.portfolio:
                self.portfolio[code].add_entry(price, qty)
            else:
                pos = Position(code)
                pos.add_entry(price, qty)
                self.portfolio[code] = pos
            self.bought_codes.add(code)
            if filled_qty >= target_qty:
                self.pending_orders.pop(code, None)
                log.info(
                    f"✅ [매수체결완료] {code} 목표 {target_qty}주 체결! (파이썬 매도 로직 가동)"
                )
                self.save()
        else:
            if code in self.portfolio:
                self.portfolio[code].add_entry(price, qty)
            else:
                pos = Position(code)
                pos.add_entry(price, qty)
                self.portfolio[code] = pos
            self.bought_codes.add(code)
            self.save()

    def _get_open_rate(self, code, price):
        if code in self.prev_close_cache:
            prev = self.prev_close_cache[code][0]
            if prev > 0:
                return (price - prev) / prev * 100, "전일종가"
        return None, None

    def _buy(self, code, price, ts, stock):
        now = time.time()
        code = code.strip()
        self._pb_pending.pop(code, None)
        if code in self._loss_blocked_codes:
            log.info(f"⛔ [손실종목-재매수차단] {code} (오늘 손실 매도 이력 있음)")
            self.funnel.hit("B01손실종목차단", code)
            return
        if code in self.bought_codes and not Config.ALLOW_REBUY_SAME_DAY:
            self.funnel.hit("B02재매수금지", code)
            return
        if code in self.portfolio or code in self.pending_orders:
            self.funnel.hit("B03보유/대기주문중", code)
            return
        if not self._can_send_buy_order(now):
            self.funnel.hit("B04주문간격(0.5s)", code)
            return
        if len(self.portfolio) >= Config.MAX_PORTFOLIO_SIZE:
            self.funnel.hit("B05포트폴리오가득", code)
            return
        if not self.order.account:
            self.funnel.hit("B06계좌없음", code)
            return
        if not self._can_send_order():
            self.funnel.hit("B07일일주문제한", code)
            return
        use_quote = True
        if (
            stock
            and stock.last_quote_ts > 0
            and time.time() - stock.last_quote_ts > 2.0
        ):
            use_quote = False
        if stock and stock.last_close > 0 and price > 0:
            if (stock.last_close - price) / price * 100.0 > Config.MAX_REALTIME_GAP_PCT:
                self.funnel.hit("B08실시간갭초과", code)
                return
        if stock and stock.ask1_price > 0 and use_quote:
            if (stock.ask1_price - price) / price * 100.0 > Config.MAX_ASK1_GAP_PCT:
                self.funnel.hit("B09매도1호가갭초과(>0.5%)", code)
                return
            calc_price = stock.ask1_price
        elif stock and stock.last_close > 0:
            calc_price = stock.last_close
        else:
            calc_price = price
        if stock and stock.upper_limit > 0 and calc_price > stock.upper_limit:
            calc_price = stock.upper_limit
        qty = int(Config.BUY_AMOUNT / calc_price) if calc_price > 0 else 1
        if qty <= 0:
            qty = 1
        self.bought_codes.add(code)
        self.pending_orders[code] = {
            "price": 0,
            "qty": qty,
            "ts": now,
            "stock": stock,
            "signal_price": price,
            "order_no": None,
            "broker_order_no": None,
            "filled_qty": 0,
            "last_fill_ts": 0.0,
        }
        order_no = self.order.buy(code, qty, 0)
        if order_no > 0:
            self.pending_orders[code]["order_no"] = order_no
            self.daily_order_count += 1
            self.funnel.hit("B10매수주문전송", code)
            log.info(f"📝 [매수주문] {code} {qty}주 시장가 (주문번호:{order_no})")
        else:
            self.funnel.hit("B11주문전송실패", code)
            self.pending_orders.pop(code, None)
            self.bought_codes.discard(code)

    def _check_exit(self, code, current_price, now):
        pos = self.portfolio.get(code)
        if not pos or pos.total_qty <= 0 or current_price <= 0:
            return
        if pos.highest_price <= 0 or current_price > pos.highest_price:
            pos.highest_price = current_price
        profit_rate = (
            (current_price - pos.avg_price) / pos.avg_price * 100.0
            if pos.avg_price > 0
            else 0.0
        )
        elapsed = now - pos.entry_time
        if Config.TS_ENABLED and not pos.is_selling:
            max_profit = (
                (pos.highest_price - pos.avg_price) / pos.avg_price * 100.0
                if pos.avg_price > 0
                else 0.0
            )
            drawdown = (
                (pos.highest_price - current_price) / pos.highest_price * 100.0
                if pos.highest_price > 0
                else 0.0
            )
            if (
                max_profit >= Config.TS_TARGET_PROFIT
                and drawdown >= Config.TS_TRAILING_DROP
            ):
                pos.is_selling = True
                pos.exit_reason = f"TS(최고:{max_profit:.2f}%, 하락:{drawdown:.2f}%)"
                pos.exit_order_no = ""
                pos.exit_order_sent_time = now
                pos.exit_cancel_pending = False
                pos.exit_send_failed = False
                pos.exit_retry_count = 0
                log.warning(
                    f"🚨 [TS 매도 발동] {code} | {pos.exit_reason} → 즉시 시장가 매도"
                )
                ret = self.order.sell(code, pos.total_qty, 0)
                if ret > 0:
                    pos.exit_order_no = str(ret)
                else:
                    pos.exit_send_failed = True
                    pos.exit_last_retry_time = now
                    log.error(f"❌ [TS 매도 실패] {code} ret={ret}")
                return
        if Config.SL_ENABLED and not pos.is_selling:
            if profit_rate <= Config.SL_STOP_LOSS_PCT:
                pos.is_selling = True
                pos.exit_reason = f"SL({profit_rate:.2f}%)"
                pos.exit_order_no = ""
                pos.exit_order_sent_time = now
                pos.exit_cancel_pending = False
                pos.exit_send_failed = False
                pos.exit_retry_count = 0
                log.warning(
                    f"🚨 [SL 매도 발동] {code} | {pos.exit_reason} → 즉시 시장가 매도"
                )
                ret = self.order.sell(code, pos.total_qty, 0)
                if ret > 0:
                    pos.exit_order_no = str(ret)
                else:
                    pos.exit_send_failed = True
                    pos.exit_last_retry_time = now
                    log.error(f"❌ [SL 매도 실패] {code} ret={ret}")
                return
        if Config.PYTHON_EMERGENCY_EXIT_ENABLED and not pos.is_selling:
            last_attempt = self._emergency_exit_attempts.get(code, 0.0)
            if now - last_attempt >= Config.EMERGENCY_EXIT_COOLDOWN:
                exit_reason = None
                if profit_rate <= Config.PYTHON_EMERGENCY_STOP_LOSS_PCT:
                    exit_reason = f"비상탈출(치명적손실 {profit_rate:+.2f}%)"
                elif elapsed >= Config.PYTHON_EMERGENCY_TIMEOUT_SEC:
                    exit_reason = f"비상탈출(장기보유 {elapsed/60:.0f}분 경과)"
                if exit_reason:
                    log.error(
                        f"🚨🚨 [비상 탈출 발동] {code} | {exit_reason} → 즉시 시장가 매도 강제 실행!"
                    )
                    pos.is_selling = True
                    pos.exit_reason = exit_reason
                    pos.exit_order_no = ""
                    pos.exit_order_sent_time = now
                    pos.exit_cancel_pending = False
                    pos.exit_send_failed = False
                    pos.exit_retry_count = 0
                    self._emergency_exit_attempts[code] = now
                    ret = self.order.sell(code, pos.total_qty, 0)
                    if ret > 0:
                        pos.exit_order_no = str(ret)
                    else:
                        pos.exit_send_failed = True
                        pos.exit_last_retry_time = now
                    return
        if pos.is_selling:
            if pos.exit_send_failed:
                if now - pos.exit_last_retry_time >= Config.EXIT_RETRY_COOLDOWN_SECONDS:
                    pos.exit_retry_count += 1
                    log.info(
                        f"🔁 [매도 재전송 #{pos.exit_retry_count}] {code} {pos.total_qty}주 (시장가)"
                    )
                    ret = self.order.sell(code, pos.total_qty, 0)
                    if ret > 0:
                        pos.exit_send_failed = False
                        pos.exit_order_no = str(ret)
                        pos.exit_order_sent_time = now
                    else:
                        pos.exit_last_retry_time = now
                return
            if not pos.exit_order_no and not pos.exit_cancel_pending:
                if now - pos.exit_order_sent_time >= 8.0:
                    pos.exit_retry_count += 1
                    log.error(
                        f"🚨 [주문번호 미확보] {code} 비상 재전송 #{pos.exit_retry_count}"
                    )
                    ret = self.order.sell(code, pos.total_qty, 0)
                    if ret > 0:
                        pos.exit_order_no = str(ret)
                        pos.exit_order_sent_time = now
                return
            if pos.exit_order_no and not pos.exit_cancel_pending:
                if now - pos.exit_order_sent_time >= Config.TS_SELL_WAIT_SEC:
                    self.order.cancel(code, pos.exit_order_no, pos.total_qty)
                    pos.exit_cancel_pending = True
                    pos.exit_cancel_sent_time = now
                    log.warning(
                        f"↩ [미체결 취소요청] {code} 주문:{pos.exit_order_no} ({pos.exit_reason})"
                    )
                return
            if pos.exit_cancel_pending:
                if now - pos.exit_cancel_sent_time >= Config.TS_CANCEL_WAIT_SEC:
                    if pos.exit_retry_count >= Config.EXIT_MAX_RETRY:
                        log.error(
                            f"🚨🚨 [매도 실패 {Config.EXIT_MAX_RETRY}회 초과] {code} | {pos.exit_reason}"
                        )
                        log.error(
                            f"🚨🚨 HTS에서 수동 매도 필수! (파이썬 재시도 중단, portfolio 유지)"
                        )
                        pos.exit_retry_count = 0
                        pos.exit_cancel_pending = False
                        pos.exit_order_no = ""
                        pos.exit_order_sent_time = now
                        return
                    pos.exit_retry_count += 1
                    log.error(
                        f"🚨 [취소 무응답] {code} 강제 시장가 재전송 #{pos.exit_retry_count}"
                    )
                    pos.exit_cancel_pending = False
                    pos.exit_order_no = ""
                    ret = self.order.sell(code, pos.total_qty, 0)
                    if ret > 0:
                        pos.exit_order_no = str(ret)
                        pos.exit_order_sent_time = now
                    else:
                        pos.exit_send_failed = True
                        pos.exit_last_retry_time = now
                return

    def _process_reentry_cooldown(self):
        if not Config.ALLOW_REBUY_SAME_DAY:
            return
        now_ts = time.time()
        for code in list(self.bought_codes):
            if code in self._hts_selling_codes:
                continue
            if code in self.portfolio or code in self.pending_orders:
                self._reentry_cooldown.pop(code, None)
                continue
            if code not in self._reentry_cooldown:
                self._reentry_cooldown[code] = now_ts + Config.REENTRY_COOLDOWN_SECONDS
            elif now_ts > self._reentry_cooldown[code]:
                self.bought_codes.discard(code)
                self._reentry_cooldown.pop(code, None)
                log.info(f"🔄 [재매수허용] {code} 쿨다운 종료")

    def _seq_find_pattern(self, stock):  # ★수정(v22.3.19-HOTFIX64)
        """최근 상승 파동 뒤 정상 눌림을 찾는다. 반환: (패턴 dict | None, 사유 라벨)."""
        try:
            bars = list(stock.ohlc_1m)
            if len(bars) < 8:
                return None, "S01봉부족(<8)"

            # 마지막 봉은 진행 중이므로 완성봉만 패턴 구성에 사용한다.
            comp = bars[:-1]
            m = len(comp)
            if m < 7:
                return None, "S01완성봉부족(<7)"

            scan_start = max(3, m - Config.SEQ_LOOKBACK_BARS)
            best_reason = "S10상승파동없음(0.8%)"

            def bar_amount(bar):
                try:
                    return max(0.0, float(bar.get("c", 0.0))) * max(
                        0.0, float(bar.get("v", 0.0))
                    )
                except Exception:
                    return 0.0

            # 가장 최근 고점부터 확인하여 오래된 패턴이 새 패턴보다 우선되지 않게 한다.
            peak_start = max(scan_start + 2, m - Config.SEQ_MAX_PULLBACK_BARS - 1)
            for peak_idx in range(m - 2, peak_start - 1, -1):
                peak = comp[peak_idx]
                peak_high = float(peak.get("h", 0.0))
                peak_close = float(peak.get("c", 0.0))
                peak_open = float(peak.get("o", 0.0))
                peak_low = float(peak.get("l", 0.0))
                if min(peak_high, peak_close, peak_open, peak_low) <= 0:
                    best_reason = "S11고점봉가격오류"
                    continue
                if peak_high < peak_low or peak_close < peak_low or peak_close > peak_high:
                    best_reason = "S11고점봉가격오류"
                    continue

                pullback_bars = comp[peak_idx + 1 : m]
                pullback_count = len(pullback_bars)
                if pullback_count < 1 or pullback_count > Config.SEQ_MAX_PULLBACK_BARS:
                    best_reason = "S12눌림봉수범위밖"
                    continue

                # 고점 이전 최대 9개 완성봉의 최저점에서 고점까지의 실제 상승폭 계산.
                pre_start = max(0, peak_idx - min(9, Config.SEQ_LOOKBACK_BARS - 3))
                pre_bars = comp[pre_start:peak_idx]
                if len(pre_bars) < 3:
                    best_reason = "S13상승기준봉부족"
                    continue
                impulse_low = min(float(b.get("l", 0.0)) for b in pre_bars if float(b.get("l", 0.0)) > 0)
                if impulse_low <= 0 or peak_high <= impulse_low:
                    best_reason = "S14상승폭계산오류"
                    continue
                impulse_pct = (peak_high - impulse_low) / impulse_low * 100.0
                if impulse_pct < Config.SEQ_MIN_IMPULSE_PCT:
                    best_reason = "S10상승파동없음(0.8%)"
                    continue

                # 고점봉은 양봉 또는 종가가 봉 범위의 중상단에 위치한 봉만 인정한다.
                peak_range = peak_high - peak_low
                if peak_range <= 0:
                    best_reason = "S15고점봉형태불량"
                    continue
                close_position = (peak_close - peak_low) / peak_range
                if peak_close < peak_open * 0.998 or close_position < 0.55:
                    best_reason = "S15고점봉형태불량"
                    continue

                pullback_low = min(float(b.get("l", 0.0)) for b in pullback_bars)
                if pullback_low <= 0 or pullback_low >= peak_high:
                    best_reason = "S16눌림저점오류"
                    continue
                depth = (peak_high - pullback_low) / peak_high * 100.0
                if depth < Config.SEQ_PULLBACK_MIN_PCT:
                    best_reason = "S17눌림부족(<0.35%)"
                    continue
                if depth > Config.SEQ_PULLBACK_MAX_PCT:
                    best_reason = "S18눌림과다(>2.5%)"
                    continue
                if pullback_low <= impulse_low * 1.001:
                    best_reason = "S19상승시작저점이탈"
                    continue

                # 눌림은 음봉 연속을 강제하지 않는다. 횡보/아랫꼬리/동일 종가를 허용하되
                # 눌림 평균 거래대금이 상승 파동 평균의 1.5배를 넘으면 매도압력 과다로 본다.
                impulse_bars = comp[max(pre_start, peak_idx - 2) : peak_idx + 1]
                impulse_amt_avg = (
                    sum(bar_amount(b) for b in impulse_bars) / len(impulse_bars)
                    if impulse_bars
                    else 0.0
                )
                pullback_amt_avg = sum(bar_amount(b) for b in pullback_bars) / pullback_count
                if impulse_amt_avg > 0 and pullback_amt_avg > impulse_amt_avg * Config.SEQ_PB_AMT_RATIO_MAX:
                    best_reason = "S20눌림매도대금과다"
                    continue

                # 최근 2개 눌림봉의 고가를 회복해야 하므로 단순 저점 반등만으로 매수하지 않는다.
                trigger_bars = pullback_bars[-2:]
                trigger = max(float(b.get("h", 0.0)) for b in trigger_bars)
                if trigger <= pullback_low or trigger >= peak_high:
                    best_reason = "S21반등돌파가격불량"
                    continue

                key = (
                    round(peak_high, 4),
                    round(impulse_low, 4),
                    round(pullback_low, 4),
                    round(trigger, 4),
                    pullback_count,
                )
                return (
                    {
                        "key": key,
                        "k": pullback_count,
                        "trigger": trigger,
                        "pb_low": pullback_low,
                        "pattern_high": peak_high,
                        "impulse_low": impulse_low,
                        "impulse_pct": impulse_pct,
                        "depth": depth,
                        "pullback_amt_ratio": (
                            pullback_amt_avg / impulse_amt_avg
                            if impulse_amt_avg > 0
                            else 0.0
                        ),
                    },
                    "",
                )
            return None, best_reason
        except Exception:
            log.error(f"⚠ [SEQ패턴탐색오류] {getattr(stock, 'code', '?')}\n{traceback.format_exc()}")
            return None, "S99패턴탐색예외"

    def _seq_step(self, code, stock, price, ts):  # ★수정(v22.3.19-HOTFIX64)
        """상승 파동→눌림→단기 고점 회복 돌파→유지/수급 확인 후 매수."""
        try:
            if (
                code in self.bought_codes
                or code in self.portfolio
                or code in self.pending_orders
                or code in self._loss_blocked_codes
            ):
                self._seq_pending.pop(code, None)
                return

            done = self._seq_done.setdefault(code, set())
            st = self._seq_pending.get(code)
            if st is None:
                pat, reason = self._seq_find_pattern(stock)
                if pat is None:
                    self.funnel.hit(reason, code)
                    return
                if pat["key"] in done:
                    self.funnel.hit("S22이미처리패턴", code)
                    return
                pat["ts"] = ts
                pat["above_ts"] = ts if price > pat["trigger"] else None
                pat["last_order_attempt_ts"] = 0.0
                self._seq_pending[code] = pat
                self.funnel.hit("S23상승-눌림패턴포착", code)
                log.info(
                    f"📐 [SEQ패턴포착] {code} 상승:{pat['impulse_pct']:.2f}% 눌림봉:{pat['k']}개 "
                    f"눌림:{pat['depth']:.2f}% 거래대금비:{pat['pullback_amt_ratio']:.2f}x "
                    f"저점:{pat['pb_low']:,.0f} 돌파기준:{pat['trigger']:,.0f} 현재:{price:,.0f}"
                )
                # 패턴이 처음 확인된 틱에 이미 돌파한 경우에도 이후 유지 확인을 진행한다.
                if pat["above_ts"] is None:
                    return
                st = pat

            if ts - st["ts"] > Config.SEQ_TIMEOUT_SEC:
                log.info(f"⌛ [SEQ대기만료] {code} 기준:{st['trigger']:,.0f} 현재:{price:,.0f}")
                self.funnel.hit("S31대기만료", code)
                done.add(st["key"])
                self._seq_pending.pop(code, None)
                return

            if price <= st["pb_low"]:
                log.info(f"🚫 [SEQ눌림저점이탈] {code} 저점:{st['pb_low']:,.0f} 현재:{price:,.0f}")
                self.funnel.hit("S32눌림저점이탈취소", code)
                done.add(st["key"])
                self._seq_pending.pop(code, None)
                return

            trigger = st["trigger"]
            if price <= trigger:
                st["above_ts"] = None
                self.funnel.hit("S33반등돌파대기", code)
                return

            chase_pct = (price - trigger) / trigger * 100.0 if trigger > 0 else 999.0
            if chase_pct > Config.SEQ_MAX_CHASE_PCT:
                st["above_ts"] = None
                self.funnel.hit("S34추격과다(>0.6%)", code)
                return

            rebound_pct = (price - st["pb_low"]) / st["pb_low"] * 100.0
            if rebound_pct < Config.SEQ_REBOUND_MIN_PCT:
                st["above_ts"] = None
                self.funnel.hit("S35눌림저점대비반등부족", code)
                return

            if st["above_ts"] is None:
                st["above_ts"] = ts
                self.funnel.hit("S36돌파유지확인중", code)
                return
            if ts - st["above_ts"] < Config.SEQ_HOLD_SEC:
                self.funnel.hit("S36돌파유지확인중", code)
                return

            # 5초 가격이 평균 및 시작 가격 위에 있어야 실제 반등 흐름으로 인정한다.
            w5 = [
                item[1]
                for item in stock.window_5s
                if len(item) >= 2 and item[1] > 0
            ]
            if len(w5) < 3 or price < sum(w5) / len(w5) or price < w5[0]:
                self.funnel.hit("S37최근5초반등지속부족", code)
                return

            if stock._last_power < Config.SEQ_POWER_MIN:
                self.funnel.hit("S38체결강도대기", code)
                return
            if stock.bid1_volume <= 0 or stock.ask1_volume > stock.bid1_volume * Config.SEQ_ASK_BID_RATIO:
                self.funnel.hit("S39호가잔량대기", code)
                return

            amt_simple, _weighted_amt, _buckets = stock.get_weighted_buy_amt(
                ts, window=Config.PB_CONFIRM_AMT_WINDOW
            )
            amt_1m = stock.get_1m_amt(ts, seconds=60)
            s_th = min(
                Config.SEQ_BUY_AMT_CAP,
                max(
                    Config.SEQ_BUY_AMT_FLOOR,
                    amt_1m / 12.0 * Config.SEQ_BUY_AMT_REL,
                ),
            )
            if amt_simple < s_th:
                self.funnel.hit("S40_5초매수대금부족", code)
                return

            _lt = time.localtime(ts)
            amt_th = 5_000_000 if (_lt.tm_hour, _lt.tm_min) < (10, 0) else Config.PB_QUALITY_AMT_1M_MIN
            if amt_1m < amt_th:
                self.funnel.hit("S41_1분거래대금부족", code)
                return

            # 동일 패턴에서 주문 함수가 실패/지연할 때 매 틱마다 중복 호출하지 않도록 간격 제한.
            if ts - st.get("last_order_attempt_ts", 0.0) < 3.0:
                self.funnel.hit("S42주문재시도대기", code)
                return
            st["last_order_attempt_ts"] = ts
            self.funnel.hit("S43반등확인통과→매수호출", code)
            log.info(
                f"🎯 [SEQ매수호출] {code} 가격:{price:,.0f} 돌파:{trigger:,.0f} "
                f"눌림저점대비반등:{rebound_pct:.2f}% 추격:{chase_pct:.2f}% "
                f"5초매수대금:{amt_simple:,.0f}(기준 {s_th:,.0f}) "
                f"1분대금:{amt_1m:,.0f} 체결강도:{stock._last_power:.0f}"
            )
            self._buy(code, price, ts, stock)
            if code in self.bought_codes or code in self.pending_orders:
                done.add(st["key"])
                self._seq_pending.pop(code, None)
        except Exception:
            log.error(f"⚠ [SEQ오류] {code}\n{traceback.format_exc()}")

    def _cleanup_pb_pending(self):
        if not self._pb_pending:
            return
        now_cleanup = time.time()
        expired = []
        for pcode, pstate in list(self._pb_pending.items()):
            if (
                pcode in self.portfolio
                or pcode in self.pending_orders
                or pcode in self.bought_codes
            ):
                self._pb_pending.pop(pcode, None)
                continue
            pstk = self.data.get(pcode)
            if not pstk or pstk.last_close <= 0:
                continue
            if (
                pstk.last_close
                <= pstate["price"] * (1 - Config.PB_CONFIRM_MAX_DROP_PCT / 100.0)
                or (now_cleanup - pstate["ts"]) > Config.PB_CONFIRM_TIMEOUT_SEC
            ):
                expired.append(pcode)
        for pcode in expired:
            self._pb_pending.pop(pcode, None)

    def _check_tick_watchdog(self):
        if (
            not Config.TICK_WATCHDOG_ENABLED
            or not self.is_market_open()
            or not self._condition_codes
        ):
            return
        now = time.time()
        if self._last_any_tick_ts <= 0:
            self._last_any_tick_ts = now
            return
        if (
            now - self._last_any_tick_ts < Config.TICK_STALL_SECONDS
            or now - self._last_tick_watchdog_ts < Config.TICK_WATCHDOG_COOLDOWN
        ):
            return
        self._last_tick_watchdog_ts = now
        try:
            if self.k.dynamicCall("GetConnectState()") == 1:
                self.k.dynamicCall("SetRealRemove(QString, QString)", "1001", "ALL")
                self.k.dynamicCall("SetRealRemove(QString, QString)", "1002", "ALL")
                self._active_watch = set()
                self._refresh_active()
        except:
            pass

    def _print_pb_funnel(self, now):
        if not Config.PB_FUNNEL_ENABLED:
            return
        if now - self._last_funnel_print < Config.PB_FUNNEL_INTERVAL_SEC:
            return
        self._last_funnel_print = now
        if not self.is_market_open():
            return
        try:
            calls, codes = self.funnel.snapshot_and_reset()
            total = len(self.data.stocks)
            n_init = n_bars = n_ma = 0
            for s in self.data.stocks.values():
                if s._init_done:
                    n_init += 1
                if len(s.ohlc_1m) >= Config.PULLBACK_LOOKBACK_BARS + 1:
                    n_bars += 1
                if s.ma_3m > 0 and s.ma_long_3m > 0:
                    n_ma += 1
            log.info(
                f"📊 [PB진단] 추적:{total} 조건검색:{len(self._condition_codes)} 초기봉완료:{n_init} "
                f"31봉이상:{n_bars} MA산출:{n_ma} 실패코드:{len(self.failed_codes)} "
                f"전일종가캐시:{len(self.prev_close_cache)} 매수시간:{self.is_buy_time()}"
            )
            groups = (
                ("P", "사전게이트"),
                ("S", "순서패턴"),  # ★수정(v22.3.19-HOTFIX62)
                ("D", "검출기"),
                ("C", "반등확인"),
                ("B", "주문"),
            )
            printed = False
            for g, title in groups:
                keys = sorted(k for k in calls if k.startswith(g))
                if not keys:
                    continue
                parts = [f"{k}:{calls[k]}({len(codes.get(k, ()))}종)" for k in keys]
                log.info(
                    f"📊 [PB퍼널-{title} {int(Config.PB_FUNNEL_INTERVAL_SEC)}s] "
                    + " | ".join(parts)
                )
                printed = True
            if not printed:
                log.info(
                    f"📊 [PB퍼널] 최근 {int(Config.PB_FUNNEL_INTERVAL_SEC)}초간 평가된 틱 없음 (대기틱 처리/조건검색 종목 확인 필요)"
                )
        except Exception as e:
            log.error(f"⚠ [PB퍼널 출력오류] {e}")

    def process(self):
        now = time.time()
        now_lt = time.localtime()
        if (now_lt.tm_hour, now_lt.tm_min) >= (
            Config.STATS_PRINT_HOUR,
            Config.STATS_PRINT_MIN,
        ):
            self._print_daily_stats()
        else:
            self._daily_stats_logged = False
        if self._heartbeat_count % 100 == 0:
            for code in list(self.failed_codes):
                if time.time() - self._failed_time.get(code, 0) > 300:
                    self.failed_codes.remove(code)
                    self._failed_time.pop(code, None)
                    self._init_req_queue.append(code)
        self._process_init_queue()
        self._process_prev_close_queue()
        self._auto_sync()
        if now - self._last_usb_backup_time >= Config.USB_BACKUP_INTERVAL:
            self._last_usb_backup_time = now
            self.backup_to_usb()
        if self._heartbeat_count % 100 == 0:
            self._process_reentry_cooldown()
        self._cleanup_pb_pending()
        self._check_tick_watchdog()
        self._print_pb_funnel(now)
        for code, pos in list(self.portfolio.items()):
            stk = self.data.get(code)
            if stk and stk.last_close > 0:
                self._check_exit(code, stk.last_close, now)
        expired_pending = []
        for code, pending in list(self.pending_orders.items()):
            if now - pending.get("ts", 0) < Config.PENDING_TIMEOUT:
                continue
            cancel_no = pending.get("broker_order_no") or pending.get("order_no")
            if cancel_no and pending.get("filled_qty", 0) < pending.get("qty", 0):
                self.k.dynamicCall(
                    "SendOrder(QString, QString, QString, int, QString, int, int, QString, QString)",
                    [
                        f"CNL_{cancel_no}",
                        self.order._get_screen(code),
                        self.account,
                        4,
                        code,
                        pending["qty"] - pending.get("filled_qty", 0),
                        0,
                        "00",
                        str(cancel_no),
                    ],
                )
            expired_pending.append(code)
        for code in expired_pending:
            if code in self.pending_orders:
                if self.pending_orders[code].get("filled_qty", 0) == 0:
                    self.bought_codes.discard(code)
                self.pending_orders.pop(code, None)
        if self._heartbeat_count % 30 == 0:
            expired = [
                c
                for c, t in self._exit_grace.items()
                if now - t > Config.EXIT_GRACE_SECONDS
            ]
            for code in expired:
                self._exit_grace.pop(code, None)
                self._condition_codes.discard(code)
            if expired:
                self._refresh_active()
        self._heartbeat_count += 1
        if self._heartbeat_count % 20 == 0:
            tick_cnt = sum(len(s.ticks) for s in self.data.stocks.values())
            log.info(
                f"💓 포트:{len(self.portfolio)} 매도중:{len(self._hts_selling_codes)} 손실차단:{len(self._loss_blocked_codes)} 대기틱:{tick_cnt} 종목:{len(self.data.stocks)} 유예:{len(self._exit_grace)} 대기주문:{len(self.pending_orders)} 초기봉큐:{len(self._init_req_queue)} 재매수금지:{len(self.bought_codes)} 반등확인대기:{len(self._pb_pending)} 순서대기:{len(self._seq_pending)} 주문횟수:{self.daily_order_count}"
            )
        if now - self._last_process < Config.PROCESS_INTERVAL:
            return
        self._last_process = now
        if not self.is_market_open():
            return
        self._processed_total = 0
        loop_start = time.time()
        try:
            for code, stock in list(self.data.items()):
                if not stock.ticks:
                    continue
                stock_tick_count = 0
                while stock.ticks and self._processed_total < Config.MAX_TICKS_PER_LOOP:
                    if time.time() - loop_start > 0.15 or stock_tick_count >= 200:
                        break
                    try:
                        ts, price, delta_vol, power, delta_amt = stock.ticks.popleft()
                    except:
                        break
                    stock_tick_count += 1
                    if price <= 0:
                        self._processed_total += 1
                        continue
                    stock.last_close = price
                    stock.update_window_5s(ts, price, delta_amt)
                    stock.update_ohlc(self._get_bucket(ts), price, delta_vol, ts)
                    if self.portfolio.get(code):
                        self.funnel.hit("P1보유중", code)
                        self._processed_total += 1
                        continue
                    if code in self.bought_codes and not Config.ALLOW_REBUY_SAME_DAY:
                        self.funnel.hit("P2재매수금지", code)
                        self._processed_total += 1
                        continue
                    # ★수정(v22.3.19-HOTFIX62): 순서 패턴 경로 (큰양봉>양봉>눌림>눌림>반등확인). 매수/대기주문이 생기면 기존 경로는 건너뜀
                    if (
                        Config.SEQ_ENABLED
                        and self.is_buy_time()
                        and code in self._condition_codes
                    ):
                        self._seq_step(code, stock, price, ts)
                        if (
                            code in self.bought_codes
                            or code in self.pending_orders
                            or code in self.portfolio
                        ):
                            self._processed_total += 1
                            continue
                        # ★HOTFIX64: 새 상승-눌림-반등 경로가 활성화된 종목은 구형 D*/C* 경로가
                        # 별도 신호로 매수하지 않도록 우회한다. 주문/체결/매도 코드는 그대로 둔다.
                        if Config.SEQ_PRIMARY_ONLY:
                            self._processed_total += 1
                            continue
                    if code in self._pb_pending:
                        pstate = self._pb_pending[code]
                        pfirst, pts = pstate["price"], pstate["ts"]
                        pelapsed = ts - pts
                        # ★수정(v22.3.17-HOTFIX60): 진단용 최고 상승률 추적
                        _g_now = (price - pfirst) / pfirst * 100.0
                        if _g_now > pstate.get("max_gain", -99.0):
                            pstate["max_gain"] = _g_now
                        if (
                            price
                            <= pfirst * (1 - Config.PB_CONFIRM_MAX_DROP_PCT / 100.0)
                            or pelapsed > Config.PB_CONFIRM_TIMEOUT_SEC
                        ):
                            log.info(
                                f"🧾 [PB확인탈락-C1] {code} 경과:{pelapsed:.0f}s 현재:{_g_now:+.2f}% 최고:{pstate.get('max_gain', 0.0):+.2f}% 마지막막힘:{pstate.get('last_fail', '-')} 게이트별(C0제외):{_fmt_fails(pstate)}"
                            )  # ★수정(v22.3.17-HOTFIX60)
                            self.funnel.hit("C1하락/타임아웃취소", code)
                            pstate["last_fail"] = "C1하락/타임아웃취소"
                            _pf = pstate.setdefault("fails", {})
                            _pf["C1하락/타임아웃취소"] = _pf.get("C1하락/타임아웃취소", 0) + 1
                            del self._pb_pending[code]
                            self._processed_total += 1
                            continue
                        # ★수정(v22.3.16-HOTFIX58): 하드코딩 45.0 → Config.PB_CONFIRM_EARLY_ABORT_SEC (값 동일 45초)
                        if pelapsed > Config.PB_CONFIRM_EARLY_ABORT_SEC:
                            log.info(
                                f"🧾 [PB확인탈락-C2] {code} 경과:{pelapsed:.0f}s 현재:{_g_now:+.2f}% 최고:{pstate.get('max_gain', 0.0):+.2f}% 마지막막힘:{pstate.get('last_fail', '-')} 게이트별(C0제외):{_fmt_fails(pstate)}"
                            )  # ★수정(v22.3.17-HOTFIX60)
                            self.funnel.hit("C2_45초초과취소", code)
                            pstate["last_fail"] = "C2_45초초과취소"
                            _pf = pstate.setdefault("fails", {})
                            _pf["C2_45초초과취소"] = _pf.get("C2_45초초과취소", 0) + 1
                            del self._pb_pending[code]
                            self._processed_total += 1
                            continue
                        gain_from_signal = (price - pfirst) / pfirst * 100.0
                        if (
                            pelapsed >= Config.PB_CONFIRM_MIN_SEC
                            and gain_from_signal >= Config.PB_CONFIRM_MIN_GAIN_PCT
                        ):
                            sig = pstate["signal"]
                            # ★수정(v22.3.16-HOTFIX58): C3 상한을 D17(동적 상한, 최대 4%)과 동일하게 통일 (기존 2.0% 고정으로 2~4% 신호가 첫 확인에서 사라짐)
                            _c3_rebound_max = sig.get(
                                "rebound_max_pct", Config.PB_REBOUND_MAX_HARD
                            )
                            if (price - sig["pullback_low"]) / sig[
                                "pullback_low"
                            ] * 100.0 > _c3_rebound_max:
                                self.funnel.hit("C3반등과다취소", code)
                                pstate["last_fail"] = "C3반등과다취소"
                                _pf = pstate.setdefault("fails", {})
                                _pf["C3반등과다취소"] = _pf.get("C3반등과다취소", 0) + 1
                                del self._pb_pending[code]
                                self._processed_total += 1
                                continue
                            # ★수정(v22.3.17-HOTFIX60): HOTFIX59 C3A — 눌림 저점 대비 +0.3% 회복 확인 (삭제 없이 대기)
                            _pb_low = safe_float(sig.get("pullback_low", 0), 0.0)
                            if _pb_low <= 0 or price < _pb_low * 1.003:
                                self.funnel.hit("C3A눌림저점방어/회복부족", code)
                                pstate["last_fail"] = "C3A눌림저점방어/회복부족"
                                _pf = pstate.setdefault("fails", {})
                                _pf["C3A눌림저점방어/회복부족"] = _pf.get("C3A눌림저점방어/회복부족", 0) + 1
                                self._processed_total += 1
                                continue
                            # ★수정(v22.3.18-HOTFIX61): C3B — 최근 5초 가격이 5초 평균 이상이고 5초 시작가 이상이어야 함
                            #   (기존 3틱 비하락+순상승은 동일가 틱이 많은 종목에서 대부분 탈락)
                            _w5 = [
                                item[1]
                                for item in stock.window_5s
                                if len(item) >= 2 and item[1] > 0
                            ]
                            if len(_w5) < 3 or not (
                                price >= sum(_w5) / len(_w5) and price >= _w5[0]
                            ):
                                self.funnel.hit("C3B반등지속성부족", code)
                                pstate["last_fail"] = "C3B반등지속성부족"
                                _pf = pstate.setdefault("fails", {})
                                _pf["C3B반등지속성부족"] = _pf.get("C3B반등지속성부족", 0) + 1
                                self._processed_total += 1
                                continue
                            if (
                                stock._last_power < Config.PB_CONFIRM_POWER_MIN
                                or stock.ask1_volume
                                > stock.bid1_volume * Config.PB_CONFIRM_ASK_BID_RATIO
                            ):
                                self.funnel.hit("C4체결강도/호가잔량대기", code)  # ★수정(v22.3.17-HOTFIX60): 한 틱 스냅샷으로 삭제하지 않고 대기
                                pstate["last_fail"] = "C4체결강도/호가잔량대기"
                                _pf = pstate.setdefault("fails", {})
                                _pf["C4체결강도/호가잔량대기"] = _pf.get("C4체결강도/호가잔량대기", 0) + 1
                                self._processed_total += 1
                                continue
                            # ★수정(HOTFIX50 유지 + HOTFIX51 가드): C5 None은 통과, 미달만 삭제, 틱마다 재요청 금지
                            open_rate, rate_basis = self._get_open_rate(code, price)
                            if open_rate is not None:
                                if open_rate < sig["open_rate_min"]:
                                    self.funnel.hit("C5시가등락률미달", code)
                                    pstate["last_fail"] = "C5시가등락률미달"
                                    _pf = pstate.setdefault("fails", {})
                                    _pf["C5시가등락률미달"] = _pf.get("C5시가등락률미달", 0) + 1
                                    del self._pb_pending[code]
                                    self._processed_total += 1
                                    continue
                            else:
                                if (
                                    code not in self.prev_close_cache
                                    and not self._prev_close_requesting
                                    and code not in self._prev_close_request_queue
                                ):
                                    self.request_prev_close(code, force=True)
                            if (sig["breakout_high"] - price) / sig[
                                "breakout_high"
                            ] * 100.0 < Config.PB_MIN_DISTANCE_FROM_HIGH_PCT:
                                self.funnel.hit("C6고점근접(<0.3%)", code)
                                pstate["last_fail"] = "C6고점근접(<0.3%)"
                                _pf = pstate.setdefault("fails", {})
                                _pf["C6고점근접(<0.3%)"] = _pf.get("C6고점근접(<0.3%)", 0) + 1
                                self._processed_total += 1
                                continue
                            amt_simple, amt_weighted, amt_buckets = (
                                stock.get_weighted_buy_amt(
                                    ts, window=Config.PB_CONFIRM_AMT_WINDOW
                                )
                            )
                            # ★수정(v22.3.17-HOTFIX60): C7 기준을 종목 수급에 맞춰 상대화 (최근 60초 평균 5초 거래대금 × REL, FLOOR~상한 사이)
                            _c7_th = min(
                                Config.PB_CONFIRM_BUY_AMT_MIN,
                                max(
                                    Config.PB_CONFIRM_BUY_AMT_FLOOR,
                                    stock.get_1m_amt(ts, seconds=60)
                                    / 12.0
                                    * Config.PB_CONFIRM_BUY_AMT_REL,
                                ),
                            )
                            if amt_simple < _c7_th:
                                self.funnel.hit("C7_5초매수금부족(상대기준)", code)
                                pstate["last_fail"] = "C7_5초매수금부족(상대기준)"
                                _pf = pstate.setdefault("fails", {})
                                _pf["C7_5초매수금부족(상대기준)"] = _pf.get("C7_5초매수금부족(상대기준)", 0) + 1
                                self._processed_total += 1
                                continue
                            if Config.PB_CONFIRM_BUY_WEIGHT and len(amt_buckets) >= 5:
                                recent_2 = amt_buckets[-2] + amt_buckets[-1]
                                oldest_2 = amt_buckets[0] + amt_buckets[1]
                                last_1 = amt_buckets[-1]
                                if not (recent_2 > oldest_2 and last_1 >= max(1_000_000, _c7_th * 0.25)):  # ★수정(v22.3.17-HOTFIX60): 고정 500만 → 상대
                                    self.funnel.hit("C8매수세가속부족", code)
                                    pstate["last_fail"] = "C8매수세가속부족"
                                    _pf = pstate.setdefault("fails", {})
                                    _pf["C8매수세가속부족"] = _pf.get("C8매수세가속부족", 0) + 1
                                    self._processed_total += 1
                                    continue
                                # ★수정(v22.3.19-HOTFIX63): C8A 완화 — 최근 2초 매수대금이 앞 2초보다 5% 초과 증가 + 마지막 1초 100만원/ C7 기준 20% 이상
                                if not (
                                    recent_2 > oldest_2 * 1.05
                                    and last_1 >= max(1_000_000, _c7_th * 0.20)
                                ):
                                    self.funnel.hit("C8A매수세증가강도부족", code)
                                    pstate["last_fail"] = "C8A매수세증가강도부족"
                                    _pf = pstate.setdefault("fails", {})
                                    _pf["C8A매수세증가강도부족"] = _pf.get("C8A매수세증가강도부족", 0) + 1
                                    self._processed_total += 1
                                    continue
                            # ★수정(HOTFIX51): C9 분 변경만 스킵, 같은 분이면 원본 검사
                            if len(stock.ohlc_1m) >= 1:
                                if self._get_bucket(ts) != self._get_bucket(pts):
                                    pass
                                else:
                                    cur_bar = stock.ohlc_1m[-1]
                                    base_open = cur_bar.get("o", 0)
                                    if base_open > 0:
                                        cur_bar_pct = (
                                            (price - base_open) / base_open * 100.0
                                        )
                                        if (
                                            cur_bar_pct
                                            < Config.PB_CONFIRM_CURRENT_BAR_MIN
                                            or cur_bar_pct
                                            > Config.PB_CONFIRM_CURRENT_BAR_MAX
                                        ):
                                            self.funnel.hit(
                                                "C9현재봉상승률(0.1~2.5%)이탈", code
                                            )
                                            pstate["last_fail"] = "C9현재봉상승률(0.1~2.5%)이탈"
                                            _pf = pstate.setdefault("fails", {})
                                            _pf["C9현재봉상승률(0.1~2.5%)이탈"] = _pf.get("C9현재봉상승률(0.1~2.5%)이탈", 0) + 1
                                            self._processed_total += 1
                                            continue
                            # ★수정(HOTFIX51): C10 봉 시작 시각 기준, 5초 미만은 대기
                            if len(stock.ohlc_1m) >= 2:
                                cur_bar = stock.ohlc_1m[-1]
                                prev_bar = stock.ohlc_1m[-2]
                                cur_bucket = self._get_bucket(ts)
                                bucket_start = (
                                    self.market_open_epoch + cur_bucket * 60
                                    if self.market_open_epoch is not None
                                    else ts
                                )
                                elapsed_sec = ts - bucket_start
                                if elapsed_sec < 5.0:
                                    self.funnel.hit("C0확인대기(5초/+0.1%미달)", code)
                                    pstate["last_fail"] = "C0확인대기(5초/+0.1%미달)"
                                    self._processed_total += 1
                                    continue
                                cur_vol_per_sec = cur_bar["v"] / float(elapsed_sec)
                                prev_vol_per_sec = prev_bar["v"] / 60.0
                                # ★수정(v22.3.16-HOTFIX58 버그수정): 직전 봉 거래량 0이면 vol_ratio 가 0 이 되어 무조건 탈락 → 999.0(통과) 처리
                                vol_ratio = (
                                    (cur_vol_per_sec / prev_vol_per_sec)
                                    if prev_vol_per_sec > 0
                                    else 999.0
                                )
                                if vol_ratio < Config.PB_CONFIRM_VOL_RATIO_MIN:
                                    self.funnel.hit(
                                        "C10거래량초당비율부족(<100%)", code
                                    )  # ★수정(v22.3.16-HOTFIX58): 라벨만 80% 로 표기 일치
                                    pstate["last_fail"] = "C10거래량초당비율부족(<100%)"
                                    _pf = pstate.setdefault("fails", {})
                                    _pf["C10거래량초당비율부족(<100%)"] = _pf.get("C10거래량초당비율부족(<100%)", 0) + 1
                                    self._processed_total += 1
                                    continue
                            self.funnel.hit("C11확인통과→매수호출", code)
                            pstate["last_fail"] = "C11확인통과→매수호출"
                            _pf = pstate.setdefault("fails", {})
                            _pf["C11확인통과→매수호출"] = _pf.get("C11확인통과→매수호출", 0) + 1
                            log.info(
                                f"✅ [PB확인통과] {code} 경과:{pelapsed:.0f}s 상승:{gain_from_signal:+.2f}% 5초매수대금:{amt_simple:,.0f}(기준 {_c7_th:,.0f}) 체결강도:{stock._last_power:.0f}"
                            )  # ★수정(v22.3.17-HOTFIX60)
                            del self._pb_pending[code]
                            self._buy(code, price, ts, stock)
                        else:
                            self.funnel.hit("C0확인대기(5초/+0.1%미달)", code)  # ★수정(v22.3.16-HOTFIX58): 라벨만 0.1% 로 표기 일치
                            pstate["last_fail"] = "C0확인대기(5초/+0.1%미달)"
                        self._processed_total += 1
                        continue
                    if self.is_buy_time() and code in self._condition_codes:
                        sig_consol, sig_pb = None, None
                        dp = stock.get_dynamic_pullback_params(ts)
                        if not dp.get("blocked", False):
                            # ★수정(v22.3.16-HOTFIX58): 장초반 ma_long_3m 미산출(0) 시에도 ma_3m 이 있으면 안전 통과 (P5 영구 탈락 방지)
                            ma_condition_pass = (
                                stock.ma_3m > 0
                                and stock.ma_long_3m > 0
                                and stock.ma_3m >= stock.ma_long_3m * dp["ma_ratio"]
                            ) or (stock.ma_3m > 0 and stock.ma_long_3m == 0.0)
                            if ma_condition_pass:
                                self.funnel.hit("P6검출기호출", code)
                                sig_pb = self.pullback_detector.check(
                                    stock, price, ts, dp
                                )
                                if sig_pb:
                                    open_rate_gate, _ = self._get_open_rate(code, price)
                                    if open_rate_gate is None:
                                        self.funnel.hit(
                                            "P7시가등락률None(amt게이트로통과)", code
                                        )
                                        self.request_prev_close(code, force=True)
                                        last = stock._must_meta.get(
                                            "_pb_open_none_ts", 0.0
                                        )
                                        if ts - last > Config.PB_SKIP_LOG_THROTTLE_SEC:
                                            stock._must_meta["_pb_open_none_ts"] = ts
                                            log.debug(
                                                f"[PB-OPEN-NONE] {code} open_rate=None → PB 패턴 통과, amt 게이트로 검증"
                                            )
                                    elif (
                                        open_rate_gate < Config.PB_QUALITY_OPEN_RATE_MIN
                                    ):
                                        self.funnel.hit("P8시가등락률미달(<1%)", code)  # ★수정(v22.3.16-HOTFIX58): 라벨만 1% 로 표기 일치
                                        last = stock._must_meta.get(
                                            "_pb_skip_open_ts", 0.0
                                        )
                                        if ts - last > Config.PB_SKIP_LOG_THROTTLE_SEC:
                                            stock._must_meta["_pb_skip_open_ts"] = ts
                                            log.debug(
                                                f"[PB-SKIP-OPEN] {code} open_rate={open_rate_gate:.2f} < {Config.PB_QUALITY_OPEN_RATE_MIN}"
                                            )
                                        sig_pb = None
                                        self.pullback_detector._last_signal_ts.pop(code, None)  # ★수정(v22.3.17-HOTFIX60): P8 탈락 시 D99 쿨다운 환불
                                    if sig_pb:
                                        amt_1m_gate = stock.get_1m_amt(ts, seconds=60)
                                        _lt_ts = time.localtime(ts)
                                        _amt_threshold = (
                                            5_000_000
                                            if (_lt_ts.tm_hour, _lt_ts.tm_min) < (10, 0)
                                            else Config.PB_QUALITY_AMT_1M_MIN
                                        )
                                        if amt_1m_gate < _amt_threshold:
                                            self.funnel.hit(
                                                "P9_1분대금부족(<15M)", code
                                            )  # ★수정(v22.3.16-HOTFIX58): 라벨만 15M 로 표기 일치
                                            last = stock._must_meta.get(
                                                "_pb_skip_amt_ts", 0.0
                                            )
                                            if (
                                                ts - last
                                                > Config.PB_SKIP_LOG_THROTTLE_SEC
                                            ):
                                                stock._must_meta["_pb_skip_amt_ts"] = ts
                                                log.info(
                                                    f"[PB-AMT-FAIL] {code} amt_1m={amt_1m_gate:,.0f} < {_amt_threshold:,.0f} (PB 패턴 통과, 대금 부족)"
                                                )
                                            sig_pb = None
                                            self.pullback_detector._last_signal_ts.pop(code, None)  # ★수정(v22.3.17-HOTFIX60): P9 탈락 시 D99 쿨다운 환불
                            else:
                                self.funnel.hit("P5MA게이트탈락(MA미산출포함)", code)
                        else:
                            self.funnel.hit("P4유동성차단(dp)", code)
                        if (
                            sig_pb is None
                            and not Config.PB_PRIORITY_ONLY
                            and Config.CONSOL_ENABLED
                        ):
                            sig_consol = self.consol_detector.check(stock, price, ts)
                        if sig_pb:
                            if code not in self._pb_pending:
                                self.funnel.hit("P10눌림신호→반등확인대기등록", code)
                                log.info(
                                    f"📥 [PB확인대기등록] {code} 가격:{price:,.0f} 눌림:{sig_pb['pullback_pct']:.2f}% 반등:{sig_pb['rebound_pct']:.2f}% 돌파배율:{sig_pb['breakout_amt_mult']:.1f}x 반등배율:{sig_pb['rebound_amt_mult']:.1f}x"
                                )  # ★수정(v22.3.17-HOTFIX60)
                                self._pb_pending[code] = {
                                    "signal": sig_pb,
                                    "price": price,
                                    "ts": ts,
                                }
                        elif sig_consol:
                            open_rate, _ = self._get_open_rate(code, price)
                            if (
                                open_rate is not None
                                and open_rate >= Config.CONSOL_OPEN_RATE_MIN
                            ):
                                self._buy(code, price, ts, stock)
                    else:
                        self.funnel.hit(
                            (
                                "P3매수시간외"
                                if not self.is_buy_time()
                                else "P3조건검색종목아님"
                            ),
                            code,
                        )
                    self._processed_total += 1
                if (
                    time.time() - loop_start > 0.15
                    or self._processed_total >= Config.MAX_TICKS_PER_LOOP
                ):
                    break
        except Exception:
            log.error(f"⚠ Engine crash:\n{traceback.format_exc()}")

    def _refresh_active(self):
        if not self.is_market_open():
            return
        exclude_codes = self.bought_codes - set(self.portfolio.keys())
        all_codes = (self._condition_codes | set(self.portfolio.keys())) - exclude_codes
        if not all_codes:
            return
        new_active = set(list(all_codes)[: Config.MAX_ACTIVE_STOCKS])
        if new_active == self._active_watch:
            return
        for code in self._active_watch - new_active:
            if code not in self.portfolio:
                self.k.dynamicCall("SetRealRemove(QString, QString)", "1001", code)
                self.k.dynamicCall("SetRealRemove(QString, QString)", "1002", code)
        to_add = new_active - self._active_watch
        if to_add:
            fids_trade = "10;11;12;13;15;27;28;228"
            fids_quote = "41;51;61;62;63;71"
            is_initial = not self._active_watch
            first_batch = True
            for i in range(0, len(to_add), Config.REAL_REG_BATCH_SIZE):
                batch = list(to_add)[i : i + Config.REAL_REG_BATCH_SIZE]
                codes_joined = ";".join(batch)
                reg_type = "0" if (is_initial and first_batch) else "1"
                self.k.dynamicCall(
                    "SetRealReg(QString, QString, QString, QString)",
                    "1001",
                    codes_joined,
                    fids_trade,
                    reg_type,
                )
                self.k.dynamicCall(
                    "SetRealReg(QString, QString, QString, QString)",
                    "1002",
                    codes_joined,
                    fids_quote,
                    reg_type,
                )
                first_batch = False
        self._active_watch = new_active

    def _get_bucket(self, ts):
        if self.market_open_epoch is None:
            lt = time.localtime(ts)
            self.market_open_epoch = time.mktime(
                (lt.tm_year, lt.tm_mon, lt.tm_mday, 9, 0, 0, 0, 0, 0)
            )
        return (
            int((ts - self.market_open_epoch) // 60)
            if ts >= self.market_open_epoch
            else -1
        )

    def _print_daily_stats(self, force=False):
        if self._daily_stats_logged and not force:
            return
        log.info("📊  수익 통계는 HTS를 확인하세요.")
        self._daily_stats_logged = True

    def _copy_if_newer(self, src, dst_dir):
        try:
            dst = os.path.join(dst_dir, os.path.basename(src))
            if os.path.exists(dst) and os.path.getmtime(src) <= os.path.getmtime(dst):
                return False
            shutil.copy2(src, dst_dir)
            return True
        except:
            return False

    def backup_to_usb(self, force_log=False):
        if not Config.USB_BACKUP_ENABLED:
            return
        target_drive = (
            Config.USB_BACKUP_DRIVE if os.path.exists(Config.USB_BACKUP_DRIVE) else None
        )
        if not target_drive:
            return
        try:
            backup_path = os.path.join(target_drive, Config.USB_BACKUP_DIR)
            os.makedirs(backup_path, exist_ok=True)
            cnt = 0
            for src in [log.log_file, Config.STATE_FILE]:
                if os.path.exists(src) and self._copy_if_newer(src, backup_path):
                    cnt += 1
            if cnt > 0:
                log.info(f"💾 [USB백업] {cnt}개 파일 복사 완료")
        except:
            pass


class App(QMainWindow):
    def __init__(self):
        super().__init__()
        # ★수정(v22.3.16-HOTFIX58): 버전 표기
        self.setWindowTitle(
            "NoConditionHunter PRO (TS 0.9/0.3, SL -0.8, 비상 -1.2) HOTFIX64"
        )
        self.setGeometry(300, 300, 900, 600)
        # ★수정(v22.3.16-HOTFIX58): 버전 표기
        log.info(
            "⚡ NoConditionHunter PRO HOTFIX64 STARTED (상승파동≥0.8%→눌림0.35~2.5%→최근눌림고가돌파→2초유지·5초반등·수급확인 / 구형D*C*매수경로우회 / HOTFIX63 주문·매도·키움API 유지) 대기·C3B 완화·쿨다운 환불·확인로그 / 이전 58: 큰양봉 탐색 60봉·후보 조건통과봉 선정 / 눌림 0.7% / 확인 +0.1% / 5초매수대금 2천만 / 체결강도 90 / C3 상한 D17 통일 / C10 0 나눗셈 수정)"
        )
        self.k = QAxWidget("KHOPENAPI.KHOpenAPICtrl.1", self)
        self.engine = Engine(self.k, None)
        self.k.OnEventConnect.connect(self._on_login)
        self.k.OnReceiveRealData.connect(self._on_real_data)
        self.k.OnReceiveChejanData.connect(self._on_chejan)
        self.k.OnReceiveConditionVer.connect(self._on_condition_ver)
        self.k.OnReceiveTrCondition.connect(self._on_tr_condition)
        self.k.OnReceiveRealCondition.connect(self._on_real_condition)
        self.k.OnReceiveTrData.connect(self._on_receive_tr_data)
        self.k.OnReceiveMsg.connect(self._on_msg)
        self._last_real_call = {}
        self._last_cum_vol = {}
        self._data_received = set()
        self._last_condition_event = {}
        self._debug_log_count = {}
        self.balance_timer = QTimer(self)
        self.balance_timer.setSingleShot(True)
        self.balance_timer.timeout.connect(self.engine.sync_portfolio_with_account)
        self.timer = QTimer(self)
        self.timer.timeout.connect(self.engine.process)
        self.timer.start(100)
        self.cond_timer = QTimer(self)
        self.cond_timer.timeout.connect(self._request_condition)
        self.cond_timer.start(60_000)
        self.save_timer = QTimer(self)
        self.save_timer.timeout.connect(self.engine.save)
        self.save_timer.start(300_000)
        QTimer.singleShot(500, self._connect)

    def _connect(self):
        self.k.dynamicCall("CommConnect()")

    def _on_login(self, err):
        if err != 0:
            return
        acc_raw = self.k.dynamicCall("GetLoginInfo(QString)", "ACCNO")
        raw_accounts = [x.strip() for x in acc_raw.split(";") if x.strip()]
        if not raw_accounts:
            return
        first_account = raw_accounts[0]
        clean_account = first_account.replace("-", "")
        self.engine.update_account(clean_account)
        if self.engine.portfolio:
            self.engine._refresh_active()
        self.k.dynamicCall("KOA_Functions(QString, QString)", "ShowAccountWindow", "")
        self.k.dynamicCall("GetConditionLoad()")
        self.balance_timer.start(2000)

    def _on_receive_tr_data(self, screen, rqname, trcode, record, next):
        self.engine.on_receive_tr_data(screen, rqname, trcode, record, next)

    def _on_condition_ver(self, ret, msg):
        if ret == 1:
            self._find_condition()

    def _find_condition(self):
        data = self.k.dynamicCall("GetConditionNameList()")
        for item in data.split(";"):
            if not item:
                continue
            parts = item.split("^")
            if len(parts) != 2:
                continue
            idx, name = parts
            if name.strip() == Config.CONDITION_NAME:
                self.cond_idx = idx
                self._request_condition()
                return

    def _request_condition(self):
        if not hasattr(self, "cond_idx") or not self.engine.is_market_open():
            return
        try:
            self.k.dynamicCall(
                "SendConditionStop(QString, QString, int)",
                "1000",
                Config.CONDITION_NAME,
                int(self.cond_idx),
            )
        except:
            pass
        self.k.dynamicCall(
            "SendCondition(QString, QString, int, int)",
            "1000",
            Config.CONDITION_NAME,
            int(self.cond_idx),
            1,
        )

    def _on_tr_condition(self, screen, codes, name, idx, nxt):
        if name != Config.CONDITION_NAME:
            return
        clean = {
            c.strip()
            for c in codes.split(";")
            if c.strip().isdigit() and len(c.strip()) == 6
        }
        self.engine.set_conditions(clean)

    def _on_real_condition(self, code, event, name, idx):
        if name != Config.CONDITION_NAME:
            return
        c = code.strip()
        now = time.time()
        if (
            now - self._last_condition_event.get(f"{c}_{event}", 0)
            < Config.CONDITION_EVENT_DEDUP_SECONDS
        ):
            return
        self._last_condition_event[f"{c}_{event}"] = now
        if event == "I":
            self.engine.add_condition(c)
        else:
            self.engine.remove_condition(c)

    def _on_real_data(self, code, rtype, data):
        now = time.time()
        if rtype == "주식호가잔량":
            try:
                ask1_price = abs(
                    safe_int(
                        self.k.dynamicCall("GetCommRealData(QString, int)", code, 41)
                    )
                )
                ask1_vol = safe_int(
                    self.k.dynamicCall("GetCommRealData(QString, int)", code, 61)
                )
                ask2_vol = safe_int(
                    self.k.dynamicCall("GetCommRealData(QString, int)", code, 62)
                )
                ask3_vol = safe_int(
                    self.k.dynamicCall("GetCommRealData(QString, int)", code, 63)
                )
                bid1_price = abs(
                    safe_int(
                        self.k.dynamicCall("GetCommRealData(QString, int)", code, 51)
                    )
                )
                bid1_vol = safe_int(
                    self.k.dynamicCall("GetCommRealData(QString, int)", code, 71)
                )
                stock = self.engine.data.get(code)
                if stock:
                    stock.ask1_price, stock.ask1_volume = ask1_price, ask1_vol
                    stock.ask2_volume, stock.ask3_volume = ask2_vol, ask3_vol
                    stock.bid1_price, stock.bid1_volume = bid1_price, bid1_vol
                    stock.last_quote_ts = time.time()
                    if ask1_price > 0:
                        self.engine.on_quote(code, ask1_price, bid1_price)
            except:
                pass
            return
        if rtype != "주식체결":
            return
        if now - self._last_real_call.get(code, 0) < Config.REAL_DATA_INTERVAL:
            return
        self._last_real_call[code] = now
        try:
            price_raw = safe_int(
                self.k.dynamicCall(
                    "GetCommRealData(QString, int)", code, Config.FID_PRICE
                )
            )
            if price_raw == 0:
                return
            price = abs(price_raw)
            cum_vol = safe_int(
                self.k.dynamicCall(
                    "GetCommRealData(QString, int)", code, Config.FID_CUM_VOL
                )
            )
            trade_volume_str = str(
                self.k.dynamicCall(
                    "GetCommRealData(QString, int)", code, Config.FID_TRADE_VOL
                )
            ).strip()
            # ★수정(HOTFIX51): safe_int 부호 보존 이후 trade_volume_abs는 절댓값이어야 함
            trade_volume_abs = abs(safe_int(trade_volume_str))
            trade_volume = (
                -trade_volume_abs
                if (trade_volume_str.startswith("-") and trade_volume_abs > 0)
                else trade_volume_abs
            )
            power = safe_float(
                self.k.dynamicCall(
                    "GetCommRealData(QString, int)", code, Config.FID_POWER
                ),
                100.0,
            )
            stock = self.engine.data.get(code)
            if trade_volume > 0:
                is_buy = True
            elif trade_volume < 0:
                is_buy = False
            else:
                if stock and stock.last_close > 0:
                    if price > stock.last_close:
                        is_buy = True
                    elif price < stock.last_close:
                        is_buy = False
                    else:
                        is_buy = (power >= 100.0) or getattr(
                            stock, "_last_is_buy", True
                        )
                else:
                    is_buy = power >= 100.0
            if stock:
                stock._last_is_buy = is_buy
            # ★수정(HOTFIX50 유지): 첫 틱에서도 delta_vol 유실 방지
            if code not in self._last_cum_vol:
                self._last_cum_vol[code] = cum_vol
                delta_vol = trade_volume_abs if trade_volume_abs > 0 else 0
            else:
                delta_vol = max(0, cum_vol - self._last_cum_vol[code])
            self._last_cum_vol[code] = cum_vol
            delta_amt = delta_vol * price
            self.engine.on_tick(code, now, price, delta_vol, power, delta_amt, is_buy)
        except:
            pass

    def _on_msg(self, screen, rqname, trcode, msg):
        log.warning(f"📨 [서버메시지] {screen} {rqname} {msg}")
        if "800033" in str(msg) or "매도가능수량이 부족" in str(msg):
            try:
                if rqname.startswith("ORD_") or rqname.startswith("CNL_"):
                    order_no = int(rqname.split("_")[1])
                    code = self.engine.order.order_map.get(order_no)
                    if code:
                        pos = self.engine.portfolio.get(code)
                        if pos is None:
                            return
                        pos.exit_retry_count += 1
                        pos.exit_last_reject_time = time.time()
                        if pos.exit_retry_count >= Config.EXIT_MAX_RETRY:
                            log.error(
                                f"🚨🚨 [매도가능수량부족 {Config.EXIT_MAX_RETRY}회 초과] {code} | {pos.exit_reason}"
                            )
                            log.error(
                                f"🚨🚨 HTS에서 수동 매도 필수! (파이썬 portfolio에서 제거)"
                            )
                            avg_price = pos.avg_price
                            pos.is_selling = False
                            del self.engine.portfolio[code]
                            self.engine._hts_selling_codes.add(code)
                            if avg_price > 0:
                                self.engine._loss_blocked_codes.add(code)
                            self.engine._emergency_exit_attempts.pop(code, None)
                            self.engine.save()
                        else:
                            log.error(
                                f"🚨 [매도가능수량부족-재시도 {pos.exit_retry_count}/{Config.EXIT_MAX_RETRY}] {code} → 1초 후 재주문"
                            )
                            pos.exit_send_failed = True
                            pos.exit_last_retry_time = (
                                time.time() - Config.EXIT_RETRY_COOLDOWN_SECONDS + 1.0
                            )
                            pos.exit_order_no = ""
                            pos.exit_cancel_pending = False
            except Exception:
                pass

    def _on_chejan(self, gubun, cnt, fid):
        self.engine.on_chejan(gubun, fid)

    def closeEvent(self, event):
        try:
            self.engine.save()
        except:
            pass
        event.accept()
        QApplication.quit()


if __name__ == "__main__":
    app = QApplication(sys.argv)
    w = App()
    w.show()
    sys.exit(app.exec_())
