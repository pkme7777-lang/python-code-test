#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""
NoConditionHunter PRO v23.1.2-주가구간별서지임계값판
(기반: v23.1.1-Gemini컨텍스트타임아웃·초기봉시간보정·로그쓰로틀링판 ← v23.1.0-서지임계완화·진입윈도우확장·중복가드·우회판단판 ← v23.0.5-스켈핑최적화판 + Gemini 2차 판단 통합판 + 승률개선 5종)
+ ★ v21.7.4 AI 엔진 이식 (MLP 9피처, AI_CONFIDENCE_THRESHOLD=55.0)
+ ★ Gemini 2차 판단자 통합 (Google AI Studio)
+ ★ 구글 뉴스 RSS + pykrx 섹터 정보 연동 (Gemini 종합 판단)  ← API 키 불필요
+ ★수정(v23.0.1): v19.5.46 버그픽스 이식 (잔고동기화 entry_time 보존 + 주문실패 재매수금지 해제)
+ ★수정(v23.0.1): Gemini HTTP 타임아웃 명시(5초) + _judge 전체 데드라인 적용
+ ★수정(v23.0.1): 잔고동기화 제거 루프에 신규체결/주문대기 유예 추가
+ ★수정(v23.0.2): USB 백업 전면 수정 (드라이브 루트 경로/이동식 드라이브 탐지/백그라운드 주기백업/종료시 백업/로컬 유실 시 USB 복원)
+ ★수정(v23.0.2): AI 학습데이터·모델·상태파일 원자적 저장(.tmp→replace + .bak) 및 손상 시 .bak 복구
+ ★수정(v23.0.2): 체결량(FID15) 부호 소실 버그 수정 (is_buy 항상 True → 실제 매수/매도 체결 구분)
+ ★수정(v23.0.2): 15:10 강제청산 중복전송/is_selling 무시/UI블로킹(sleep) 수정
+ ★수정(v23.0.2): SetRealReg 추가등록 타입 "0"→"1" (기존 실시간 등록 종목 해제 방지)
+ ★수정(v23.0.2): opt10080 초기봉 최신→과거 순서 정렬 (체결시간 오름차순)
+ ★수정(v23.0.2): 체결통보 단위체결량/가(FID 915/914) 우선 사용 (누적 체결량 이중합산 방지, 없으면 기존 911/910)
+ ★수정(v23.0.2): MLP 역전파 w2 갱신 순서 버그 / 서지 쿨다운 코드 정규화 / Gemini 거부 쿨다운 / 시장지수 라벨·시장구분 / RSS 연결 close / 로그 날짜 분리 / 통계 문구
+ ★수정(v23.0.3): 강제청산 주문 성공 직후 is_selling/exit_* 설정(stage 99) → 같은 사이클 _check_exit 타임아웃 매도와의 중복 주문 방지
+ ★수정(v23.0.3): _get_exit_order_price — 강제청산(stage 99)은 재전송 시에도 항상 시장가
+ ★수정(v23.0.3): ai_scratch(온라인 학습분) 저장/복구 + USB 백업/복원 포함
+ ★수정(v23.0.3): _gemini_reject_until 만료 항목 주기 정리
+ ★수정(v23.0.3): 호가단위 표를 2023-01-25 개편 기준(코스피/코스닥 통일)으로 교체
+ ★수정(v23.0.3): Gemini 폴백 모델에 실존 확인된 gemini-3.5-flash / gemini-3.1-flash-lite 추가
+ ★수정(v23.0.4 - 유저 커스텀): PENDING_TIMEOUT=10.0, NEWS_RSS_TIMEOUT=2.0 적용 (SURGE_LIQUIDITY_K는 8.0 유지)
+ ★수정(v23.0.4 - 승률개선 5종 패치):
+     [1] SURGE_BUY_ONLY_MODE: 매수금액+유동성 모드
+     [2] OPEN_RATE_MAX=10.0: 고점 추격 상한
+     [3] BUY_TIME_FILTER_ENABLED=True: 시간대 필터
+     [4] AI_CONFIDENCE_THRESHOLD 55.0 → 60.0
+     [5] GEMINI_FAIL_REJECT=True: Gemini 실패 시 기본 거부
+ ★수정(v23.0.5 - 매매불가 버그픽스 3종):
+     [A] StateManager.load: 이전 세션 전일종가 캐시 폐기 (전일가 오염으로 +93% 오판 방지)
+     [B] Engine._get_open_rate: 시가/전일종가 ±35% 이상 이상치 자동 폐기 (물리적 상하한가 감안)
+     [C] SurgeEntryIntegration.mark_rejected + 재시도 30초 쿨다운 → rate 거부 시 로그/틱 폭주 차단
+ ★수정(v23.0.5 - 슬리피지 안전망):
+     - SLIPPAGE_MARKET_SELL_ENABLED=True, SLIPPAGE_MARKET_SELL_RATE=-1.5
+     - 보유 종목 순수익률이 진입가 대비 -1.5% 이하로 떨어지면
+       진행 중인 매도주문(지정가) 취소 후 시장가로 즉시 청산
+     - 외부 자동감시주문(TS 0.9%/0.3% 트레일링, SL -0.6%)이 실패/미체결된 경우의 최후 안전망
+     - exit_stage=100은 재전송 시에도 항상 시장가(_get_exit_order_price)
+ ★수정(v23.0.6 - 매수미발생 버그픽스 3종):
+     [A] Stock.get_buy_amount_min: get_1m_amt → get_1m_amt_prev 로 교체
+     [B] Stock.calculate_momentum_score: 정규화 스케일 /0.05 → /0.02
+     [C] TickWindow.evaluate: 강한 서지 예외 추가
+ ★수정(v23.0.7 - 매매재개 Config 4종):
+     [1] BUY_TIME_FILTER_ENABLED: True → False (오늘 420610 같은 12:29 신호 포착)
+     [2] SURGE_LIQUIDITY_K: 8.0 → 4.0 (buy_value 임계값 절반으로)
+     [3] SURGE_BUY_LIQUIDITY_CAP_HI: 3.0 → 2.0 (최대 임계값 60M로 제한)
+     [4] OPEN_RATE_MIN: 3.0 → 2.0 (하락장 시가등락률 하한 완화)
+ ★수정(v23.0.8 - 시가미확보 문제 수정):
+     [1] Engine._refresh_active: 실시간 FID에 16(시가) 추가
+     [2] App._on_real_data: FID 16 파싱하여 open_price_cache 갱신
+     [3] Engine.on_receive_tr_data(초기봉): opt10080 1분봉에서 당일 첫 봉 시가 추출
+     [4] Engine.process: 시가가 확보되지 않은 종목은 AI 피처 왜곡 방지를 위해 매수 스킵
+ ★수정(v23.0.9 - Gemini API 타임아웃 거부 버그픽스):
+     [1] GEMINI_HTTP_TIMEOUT_SECONDS: 5.0 → 12.0 (Gemini API 최소 데드라인 10초 미만 시 400 INVALID_ARGUMENT 거부)
+     [2] GEMINI_TIMEOUT_SECONDS: 12.0 → 25.0 (HTTP 타임아웃 12초 기준 폴백 모델 2개 이상 시도 가능하도록)
+ ★수정(v23.0.10 - Gemini 3.8 호출제한 대응):
+     [1] GeminiDecisionThread.FALLBACK_MODELS: gemini-3.8-flash, gemini-3.7-flash 제거 → 3.5 계열부터 호출
+ ★수정(v23.0.11 - Gemini 신형 키(AQ. 시작) 인식 버그픽스 + 소버그 3종):
+     [1] GeminiDecisionThread.__init__: 키 형식 검사 "AIzaSy" 접두사 강제 제거 (길이 > 20 + 안내문구 아님으로 완화)
+     [2] Engine.__init__ _gemini_ok: "AIzaSy" 접두사 강제 제거 (동일 사유)
+     [3] Engine._auto_sync: 계좌번호 미설정(로그인 전)일 때는 동기화 시도/시각 갱신 없이 대기 (로그인 직후 불필요한 ERROR 로그 + 300초 지연 방지)
+     [4] GeminiDecisionThread._judge(Gemini 폴백): approved 필드가 없으면 기본 승인(True)되던 버그 → 엄격 파서(_parse_ai_decision) 사용
+     [5] 창 제목/시작 로그 버전 표기 갱신
+ ★수정(v23.0.12 - 서지 재평가 로그 폭주 버그픽스):
+     [1] Engine.process: 조건이탈-매수제외 시 mark_rejected 호출 (같은 서지 결과가 5초간 틱마다 재평가되어 로그가 폭주하던 버그, 30초 쿨다운)
+     [2] Engine.process: AI확신도미달-매수제외 시에도 mark_rejected 호출 (동일 사유: 같은 서지 결과로 MLP 재계산/로그 반복)
+     [3] 창 제목/시작 로그 버전 표기 갱신
+ ★수정(v23.0.13 - MLP 확신도 게이트 완화 + 피처 클리핑):
+     [1] Config.AI_CONFIDENCE_THRESHOLD: 60.0 → 50.0
+     [2] Stock.extract_ai_features: 9개 피처를 합성 부트스트랩 학습 범위로 클리핑 (258M 서지 시 amt_5s≈5.2 등 학습범위 이탈로 확신도 7.3% 나오던 문제)
+     [3] 창 제목/시작 로그 버전 표기 갱신 / MLP(50%)
+ ★수정(v23.0.14 - 1분봉 초반 진입): 실시간 1분봉 시가 대비 +0.3~+0.6% 구간에서만 진입
+ ★수정(v23.0.14 - 거래량 확인): 직전 최대 5개 당일 완성 1분봉 평균 대비 현재 1분봉 예상 거래량비율 120% 이상
+ ★수정(v23.0.14 - AI 응답 지연 안전): Gemini 판단 중 1분봉이 바뀌면 이전 봉 신호 폐기 및 매수 직전 조건 재검증
+ ★수정(v23.1.0 - 매매재개 패치 6종):
+     [P1] OPEN_RATE_MAX 데드코드 삭제 (현재 코드 미참조, 실제 상한은 ENTRY_1M_PRICE_MAX_PCT)
+     [P2] 동일종목 서지/MLP/Gemini 중복 가드 10초 (SIGNAL_GUARD_SECONDS, 기존 쿨다운은 max 유지)
+     [P3] 1분봉 진입 윈도우 0.3~0.6% → 0.1~1.2%
+     [P3+] Gemini 승인 응답 후 매수 재검증 시 진입밴드/거래량 재확인 생략 (봉 bucket 검증은 유지) — AI 지연으로 인한 신호 폐기 방지
+     [P4] 강력 서지 우회 조건 교체: buy_value ≥ 1.5×min AND buy_count ≥ 4 (기존 momentum≥0.10 기반 우회는 발동 불가)
+     [P6] 조건 진입/진출 깜빡임 그레이스 120초 → 60초 (손절/강제/슬리피지 매도는 그레이스 무시 — 기존 동작 유지)
+ ★수정(v23.1.0 - 서지 임계값 완화 4종):
+     [1] SURGE_BUY_AMOUNT_MIN: 30M → 15M, MID: 50M → 25M, HIGH: 80M → 40M (CAP_LO 0.5 적용 시 실효치 7.5M/12.5M/20M)
+     [2] MOMENTUM_THRESHOLD: 0.10 → 0.03 (로그상 최대 0.099로 게이트 100% 미달이던 문제)
+ ★수정(v23.1.1 - Gemini 컨텍스트 타임아웃 / 초기봉 시간 보정 / 로그 쓰로틀링):
+     [1] GeminiDecisionThread._collect_context_safe 추가 + _judge 에서 사용: 뉴스/pykrx 섹터 수집을 별도 스레드로 실행하고 최대 GEMINI_CONTEXT_TIMEOUT_SECONDS(4초) 만 대기
+         (기존: pykrx 조회가 무타임아웃으로 최대 100초 이상 블로킹되어 Gemini 25초 데드라인 초과 → MLP 통과 종목의 AI 판단이 폐기됨)
+     [2] Engine.on_receive_tr_data(초기봉): opt10080 '일자'/'시간' 필드가 비어 있으면 '체결시간'(YYYYMMDDHHMMSS)에서 date/time 보정
+         (기존: 초기봉 date/time 이 빈 값이면 get_1m_entry_metrics 의 당일 완성 1분봉 필터에서 전부 제외되어 신규 편입/재시작 직후 거래량 기준이 없었음)
+     [3] Engine._throttled_log 추가: 동일 종목의 서지매수/MLP승인/1분봉 대기 로그를 ENTRY_LOG_THROTTLE_SECONDS(5초)에 1회로 제한 (틱마다 INFO/DEBUG 폭주 → 파일 I/O 지연 방지, 매매 로직 영향 없음)
+     [4] 창 제목/시작 로그 버전 표기 v23.1.1 로 갱신
+ ★수정(v23.1.2 - 주가 구간별 서지 매수주도금액 기준값):
+     [1] Config.SURGE_BUY_PRICE_TIERS(5구간) + SURGE_BUY_AMOUNT_ABOVE_TIERS(최상위) 도입, 기존 SURGE_BUY_AMOUNT_MIN/MID/HIGH·SURGE_BUY_PRICE_TIER_1/2(3단계) 제거
+         (1천~1만 12M / ~5만 18M / ~10만 25M / ~15만 32M / ~20만 40M / 20만 이상 50M, 하한 포함·상한 미포함, 1천 미만·가격 미확인은 첫 구간 값)
+     [2] get_surge_base_amount / get_surge_tier_label / describe_surge_tiers 추가
+         Stock.get_buy_amount_min 및 SurgeEntryIntegration.on_tick(종목 없음 경로)이 동일 함수 사용 (기준값 산정 경로 일원화)
+     [3] TickWindow.evaluate 결과에 min_surge_value 추가, '서지감지' 로그에 적용 구간·기준값 표시, 시작 로그에 구간표 표시
+     [4] 유동성 보정(CAP_LO 0.5 ~ CAP_HI 2.0배)·09:10 전 1.5배 가산·서지 판정 로직은 기존 그대로 유지
- ★ SL/TS 매도 로직 제거판 (외부 자동감시주문으로 매도 위임)
- 6분 타임아웃 매도 + 15:10 강제청산 + -1.5% 슬리피지 시장가 안전망
"""

import sys
import time
import os
import shutil
import pickle
import traceback
import threading  # ★수정(v23.0.2): USB 백그라운드 백업 / 파일 접근 락
from collections import deque
from datetime import datetime, timedelta
import math
import random
import copy
import json
from queue import Queue, Empty
from typing import Optional, Dict, Any, Tuple
from dataclasses import dataclass, field

from PyQt5.QtWidgets import QApplication, QMainWindow
from PyQt5.QAxContainer import QAxWidget
from PyQt5.QtCore import QTimer, QThread, pyqtSignal

# ★ Gemini 관련 import
try:
    from google import genai
    from google.genai import errors as genai_errors
    GEMINI_IMPORT_OK = True
except Exception as _e:
    GEMINI_IMPORT_OK = False
    print(f"⚠️ google-genai import 실패 (Gemini 비활성화됨): {_e}")

# ★ 뉴스/섹터 수집용 import
try:
    import urllib.request
    import urllib.parse
    import xml.etree.ElementTree as ET
    NEWS_IMPORT_OK = True
except Exception as _e:
    NEWS_IMPORT_OK = False
    print(f"⚠️ 뉴스 수집 모듈 import 실패: {_e}")

try:
    from pykrx import stock as pykrx_stock
    PYKRX_IMPORT_OK = True
except Exception as _e:
    PYKRX_IMPORT_OK = False
    print(f"⚠️ pykrx import 실패 (섹터 정보 비활성화): {_e}")

# ============================================================
# 0. SAFE PARSERS
# ============================================================
def safe_int(v, default=0):
    try:
        if v is None: return default
        v = str(v).strip()
        if v in ("", "None", "nan", "N/A"): return default
        v = v.replace(",", "").replace("+", "").replace("-", "").strip()
        if v == "": return default
        val = int(float(v))
        return max(0, val)
    except:
        return default

def safe_float(v, default=0.0):
    try:
        if v is None: return default
        v = str(v).strip()
        if v in ("", "None", "nan", "N/A"): return default
        v = v.replace(",", "").replace("+", "").replace("-", "").strip()
        if v == "": return default
        val = float(v)
        return max(0.0, val)
    except:
        return default

def clean_price(v):
    try:
        if v is None: return 0
        v = str(v).strip()
        if v in ("", "None", "nan", "N/A"): return 0
        v = v.replace("+", "").replace("-", "").replace(",", "").strip()
        return int(v) if v else 0
    except:
        return 0

# ============================================================
# 1. CONFIG
# ============================================================
class Config:
    PRICE_MIN        = 1000
    PRICE_MAX_RATIO  = 1.18
    SPREAD_MAX       = 0.02

    POWER_MIN        = 80.0
    POWER_MAX        = 250.0
    MAX_GAP_PCT      = 15.0

    ADX_PERIOD       = 5
    DMI_PERIOD       = 5
    MA_PERIOD        = 7
    MA_LONG_PERIOD   = 20

    VOLUME_SURGE_RATIO = 1.5
    AMOUNT_SURGE_RATIO = 1.5
    MOMENTUM_MIN = 0.1
    MOMENTUM_MAX = 0.4

    CONSOLIDATION_RANGE_MIN = 1.5
    CONSOLIDATION_RANGE_MAX = 6.0
    PULLBACK_DROP_MIN = 1.5
    PULLBACK_DROP_MAX = 3.0
    BREAKOUT_PRICE_RATIO = 0.998
    BREAKOUT_MAX_DISTANCE_PCT = 0.5
    PULLBACK_RECOVERY_RATE = 0.3

    CONSOLIDATION_LOOKBACK = 5

    UPPER_SHADOW_MAX = 40.0

    SKIP_BARS_SHORT      = 60
    SKIP_MA_CROSS        = 30
    SKIP_BELOW_MA20      = 15
    SKIP_POWER_LOW       = 10
    SKIP_AMT_DEC         = 10

    BUY_AMOUNT = 500_000
    MAX_PORTFOLIO_SIZE = 10

    INIT_BARS_1M = 200
    PATTERN_BARS_MIN = 2

    MAX_ACTIVE_STOCKS = 200
    CONDITION_NAME = "슈팅헌터자동"
    LOG_DIR = os.path.join(os.path.expanduser("~"), "trading_logs")
    STATE_FILE = os.path.join(os.path.expanduser("~"), "trading_state.pkl")
    PROCESS_INTERVAL = 0.25
    MAX_TICKS_PER_LOOP = 10000
    REAL_DATA_INTERVAL = 0
    ORDER_INTERVAL = 0.5
    EXIT_GRACE_SECONDS = 60

    REAL_REG_BATCH_SIZE = 50
    MAX_DAILY_ORDERS = 999999
    FORCE_RESET_DAILY_ORDER = False

    TR_REQUEST_INTERVAL = 1.0
    TR_MAX_RETRY = 5
    TR_REQ_TIMEOUT = 5.0

    PENDING_TIMEOUT = 10.0

    ALLOW_REBUY_SAME_DAY = False
    PREV_CLOSE_BATCH_SIZE = 10
    PREV_CLOSE_FALLBACK_RATIO = 0.98
    PREV_CLOSE_CACHE_TTL = 14400
    AUTO_SYNC_INTERVAL = 300

    BUY_START_HOUR = 9
    BUY_START_MIN = 0
    BUY_END_HOUR = 15
    BUY_END_MIN = 0

    FORCE_SELL_ENABLED = True
    FORCE_SELL_HOUR = 15
    FORCE_SELL_MIN  = 10
    FORCE_SELL_RESEND_SECONDS = 10.0
    FORCE_SELL_ORDER_GAP_SECONDS = 0.3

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

    SURGE_MIN_VALUE = 10_000_000
    SURGE_MIN_VALUE_EARLY = 15_000_000
    SURGE_EARLY_UNTIL_MIN = 10
    SURGE_MULTIPLE = 1.5
    SURGE_MIN_BUY_RATIO = 0.55
    SURGE_BASELINE_SECONDS = 15
    SURGE_SECONDS = 5
    SURGE_MIN_BASELINE_TICKS = 3
    SURGE_COOLDOWN_SECONDS = 5
    SURGE_STRENGTH_SLOPE_MIN = 0.0

    # ★수정(v23.0.14): 현재 진행 중인 1분봉 시가 기준 초반 진입 범위
    # ★수정(v23.1.0): 진입 윈도우 0.3~0.6% → 0.1~1.2% (P3)
    ENTRY_1M_PRICE_MIN_PCT = 0.1
    ENTRY_1M_PRICE_MAX_PCT = 1.2
    ENTRY_1M_VOLUME_RATIO_MIN = 120.0
    ENTRY_1M_VOLUME_LOOKBACK = 5
    ENTRY_1M_VOLUME_MIN_ELAPSED = 10.0

    OPEN_PRICE_RETRY_MAX = 5
    OPEN_PRICE_RETRY_INTERVAL = 3.0

    MOMENTUM_SHORT_PERIOD = 5
    MOMENTUM_LONG_PERIOD = 20
    # ★수정(v23.1.0): 0.10 → 0.03 (로그상 최대 0.099로 게이트 100% 미달이던 문제)
    MOMENTUM_THRESHOLD = 0.03
    MOMENTUM_WEIGHT = 0.4

    CONDITION_EVENT_DEDUP_SECONDS = 0.3
    SURGE_FAIL_LOG_INTERVAL = 5.0
    DEBUG_LOG_LIMIT = 3

    ENTRY_REQUIRE_MACD      = False
    ENTRY_REQUIRE_MA20      = False
    ENTRY_REQUIRE_ADX_MIN   = 0.0
    ENTRY_CONFIRM_TICKS     = 3
    ENTRY_QUOTE_MAX_AGE     = 2.0
    ENTRY_TICK_MAX_AGE      = 1.5

    ENTRY_REQUIRE_MA_SEC          = True
    ENTRY_MA_TF_SEC               = 30
    ENTRY_MA_PERIOD_SEC           = 20
    ENTRY_MA_SEC_BYPASS_UNTIL_MIN = 10

    BREAKOUT_TIMEOUT_SECONDS = 360.0

    EXIT_RETRY_COOLDOWN_SECONDS = 1.0
    EXIT_ORDER_NO_WARN_SECONDS = 3.0
    EXIT_ORDER_NO_MAX_WAIT_SECONDS = 8.0
    EXIT_MARKET_FILL_WAIT_SECONDS = 1.5
    EXIT_CANCEL_TIMEOUT_SECONDS = 3.0
    EXIT_CANCEL_FORCE_SELL_SECONDS = 6.0
    EXIT_FORCE_MARKET_DROP_PCT = 0.3

    # ★수정(v23.0.13): 60.0 → 50.0
    AI_CONFIDENCE_THRESHOLD = 50.0
    AI_MIN_REAL_SAMPLES = 20
    AI_RETRAIN_INTERVAL = 300
    AI_ONLINE_LR = 0.03
    AI_BATCH_LR = 0.03
    AI_RETRAIN_EPOCHS = 15
    AI_MODEL_FILE = "ai_brain_model.pkl"
    AI_TRAINING_DATA_FILE = "ai_training_data.pkl"
    AI_SCRATCH_FILE = "ai_brain_scratch.pkl"
    AI_MAX_DATASET_SIZE = 10000
    AI_INPUT_DIM = 9
    AI_HIDDEN_DIM = 14

    OBV_SLOPE_SCALE = 10_000.0
    ATR_PERIOD = 10

    FEE_RATE = 0.00015
    TAX_RATE = 0.0020

    USB_BACKUP_ENABLED = True
    USB_BACKUP_DRIVE = "E:"
    USB_BACKUP_DIR = "trading_backup"
    USB_BACKUP_INTERVAL_SECONDS = 600.0
    USB_BACKUP_MIN_GAP_SECONDS = 30.0
    USB_RESTORE_ON_START = True

    GEMINI_ENABLED = True
    # ★ 사용자님이 실제 Gemini API 키를 여기에 입력하세요.
    GEMINI_API_KEY = "실전시 정상키넣음"
    # ★수정(v23.0.9): 12.0 → 25.0 (전체 데드라인. HTTP 타임아웃 12초 기준 폴백 모델 2개 이상 시도 가능)
    GEMINI_TIMEOUT_SECONDS = 25.0
    # ★수정(v23.0.9): 5.0 → 12.0 (Gemini API 최소 데드라인 10초 — 5초는 400 INVALID_ARGUMENT 로 전 모델 거부됨)
    GEMINI_HTTP_TIMEOUT_SECONDS = 12.0
    GEMINI_DEADLINE_MARGIN_SECONDS = 1.0
    GEMINI_MAX_PENDING = 20
    GEMINI_REJECT_COOLDOWN_SECONDS = 30.0
    GEMINI_FAIL_REJECT = True

    # ★ Qwen3 1차 판단 → Gemini 폴백
    QWEN_ENABLED = True
    # OpenRouter API 키를 입력하세요: https://openrouter.ai/keys
    QWEN_API_KEY = "실전시 정상키넣음"
    QWEN_MODEL = "qwen/qwen3-coder:free"
    QWEN_BASE_URL = "https://openrouter.ai/api/v1"
    # Gemini 폴백에 시간을 남기기 위해 1차 요청은 최대 8초로 제한
    QWEN_TIMEOUT_SECONDS = 8.0

    NEWS_RSS_ENABLED = True
    NEWS_DISPLAY = 5
    NEWS_RSS_TIMEOUT = 2.0

    PYKRX_ENABLED = True
    SECTOR_CACHE_TTL = 300

    SURGE_DYNAMIC_ENABLED     = True
    SURGE_ABS_FLOOR           = 2_000_000
    SURGE_LIQUIDITY_K         = 4.0
    SURGE_DYNAMIC_MAX_MULT    = 3.0

    # ★수정(v23.1.0): 금액 임계 하향 (CAP_LO 0.5 적용 시 실효치 7.5M/12.5M/20M)
    SURGE_BUY_ONLY_MODE              = True
    # ★수정(v23.1.2): 주가 구간별 서지 매수주도금액 기준값 (구분: (상한 미포함, 기준금액))
    #   기존 SURGE_BUY_AMOUNT_MIN/MID/HIGH + SURGE_BUY_PRICE_TIER_1/2 (3단계) → 6구간으로 세분화
    #   첫 구간은 1천 미만/가격 미확인에도 적용. 마지막 구간(20만 이상)은 SURGE_BUY_AMOUNT_ABOVE_TIERS 사용
    SURGE_BUY_PRICE_TIERS = [
        (10_000,  12_000_000),    # 1,000 ~ 10,000
        (50_000,  18_000_000),    # 10,000 ~ 50,000
        (100_000, 25_000_000),    # 50,000 ~ 100,000
        (150_000, 32_000_000),    # 100,000 ~ 150,000
        (200_000, 40_000_000),    # 150,000 ~ 200,000
    ]
    SURGE_BUY_AMOUNT_ABOVE_TIERS     = 50_000_000    # 200,000 이상
    SURGE_BUY_TICK_MIN               = 3
    SURGE_BUY_LIQUIDITY_SCALE        = True
    SURGE_BUY_LIQUIDITY_CAP_LO       = 0.5
    SURGE_BUY_LIQUIDITY_CAP_HI       = 2.0
    SURGE_BUY_AMOUNT_MIN_EARLY_MULT  = 1.5
    SURGE_BUY_EARLY_UNTIL_MIN        = 10

    BUY_TIME_FILTER_ENABLED = False
    BUY_TIME_RANGES = [(9, 0, 10, 30), (13, 0, 14, 30)]

    SLIPPAGE_MARKET_SELL_ENABLED = True
    SLIPPAGE_MARKET_SELL_RATE = -1.5
    SLIPPAGE_ENTRY_GRACE_SECONDS = 5.0

    # ★수정(v23.1.0): 동일종목 서지/MLP/Gemini 중복 가드 10초 (P2, 기존 쿨다운 max 유지)
    SIGNAL_GUARD_SECONDS = 10.0

    # ★수정(v23.1.1): Gemini 판단 전 뉴스/섹터 수집 최대 대기시간 (pykrx 무타임아웃 블로킹으로 25초 데드라인을 넘기던 문제 방지)
    GEMINI_CONTEXT_TIMEOUT_SECONDS = 4.0
    # ★수정(v23.1.1): 동일 종목 반복 대기/승인 로그 출력 간격 (틱마다 INFO/DEBUG 폭주 → 파일 I/O 지연 방지)
    ENTRY_LOG_THROTTLE_SECONDS = 5.0

# ============================================================
# 1-1. 주가 구간별 서지 매수주도금액 기준값 (★수정 v23.1.2)
# ============================================================
def get_surge_base_amount(price) -> int:
    """주가에 해당하는 구간의 서지 매수주도금액 기준값. 가격 미확인(<=0)은 첫 구간 값."""
    tiers = Config.SURGE_BUY_PRICE_TIERS
    if price is None or price <= 0:
        return tiers[0][1]
    for upper, amount in tiers:
        if price < upper:
            return amount
    return Config.SURGE_BUY_AMOUNT_ABOVE_TIERS

def get_surge_tier_label(price) -> str:
    """로그 표시용 주가 구간 라벨 (예: '10,000~50,000')."""
    tiers = Config.SURGE_BUY_PRICE_TIERS
    lower = 1000
    if price is None or price <= 0:
        return f"{lower:,}~{tiers[0][0]:,}"
    for upper, _amount in tiers:
        if price < upper:
            return f"{lower:,}~{upper:,}"
        lower = upper
    return f"{lower:,}+"

def describe_surge_tiers() -> str:
    """시작 로그용 구간표 문자열."""
    parts = []
    lower = 1000
    for upper, amount in Config.SURGE_BUY_PRICE_TIERS:
        parts.append(f"{lower:,}~{upper:,}:{amount/1_000_000:.0f}M")
        lower = upper
    parts.append(f"{lower:,}+:{Config.SURGE_BUY_AMOUNT_ABOVE_TIERS/1_000_000:.0f}M")
    return " / ".join(parts)

# ============================================================
# 2. LOGGER
# ============================================================
class Logger:
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._init()
        return cls._instance
    def _init(self):
        os.makedirs(Config.LOG_DIR, exist_ok=True)
        self.log_file = f"{Config.LOG_DIR}/trade_{datetime.now().strftime('%Y%m%d')}.log"
    def _write(self, level, msg):
        ts = datetime.now().strftime("%Y-%m-%d %H:%M:%S.%f")[:-3]
        line = f"[{ts}] [{level}] {msg}"
        print(line)
        try:
            self.log_file = f"{Config.LOG_DIR}/trade_{datetime.now().strftime('%Y%m%d')}.log"
            with open(self.log_file, "a", encoding="utf-8") as f:
                f.write(line + "\n")
        except Exception as e:
            print(f"⚠️ 로그 쓰기 실패: {e}")
    def info(self, msg): self._write("INFO", msg)
    def warning(self, msg): self._write("WARN", msg)
    def error(self, msg): self._write("ERROR", msg)
    def debug(self, msg): self._write("DEBUG", msg)

log = Logger()

# ============================================================
# 2-1. 원자적 저장 + USB 드라이브 탐지/복원 헬퍼
# ============================================================
AI_FILE_LOCK = threading.RLock()

def atomic_pickle_dump(obj, path):
    tmp_path = path + ".tmp"
    with AI_FILE_LOCK:
        try:
            with open(tmp_path, "wb") as f:
                pickle.dump(obj, f)
                f.flush()
                try:
                    os.fsync(f.fileno())
                except Exception:
                    pass
        except Exception:
            try:
                if os.path.exists(tmp_path):
                    os.remove(tmp_path)
            except Exception:
                pass
            raise
        if os.path.exists(path):
            try:
                shutil.copy2(path, path + ".bak")
            except Exception:
                pass
        os.replace(tmp_path, path)

def _normalize_drive(drive):
    d = (drive or "").strip()
    if len(d) >= 2 and d[1] == ":":
        return d[:2].upper() + "\\"
    return d

def find_usb_drive():
    try:
        cfg = _normalize_drive(Config.USB_BACKUP_DRIVE)
        if cfg and os.path.isdir(cfg):
            return cfg
    except Exception:
        pass

    sys_drive = os.path.splitdrive(os.path.expanduser("~"))[0].upper()

    try:
        import ctypes
        import string
        for letter in string.ascii_uppercase:
            if (letter + ":") == sys_drive:
                continue
            root = f"{letter}:\\"
            if not os.path.isdir(root):
                continue
            if ctypes.windll.kernel32.GetDriveTypeW(root) == 2:
                return root
    except Exception:
        pass

    for d in ["D:", "E:", "F:", "G:", "H:", "I:", "J:", "U:"]:
        root = _normalize_drive(d)
        if d.upper() != sys_drive and os.path.isdir(root):
            return root
    return None

def restore_ai_files_from_usb():
    if not (Config.USB_BACKUP_ENABLED and Config.USB_RESTORE_ON_START):
        return
    try:
        drive = find_usb_drive()
        if not drive:
            return
        src_dir = os.path.join(drive, Config.USB_BACKUP_DIR)
        if not os.path.isdir(src_dir):
            return
        os.makedirs(Config.LOG_DIR, exist_ok=True)
        for name in (Config.AI_MODEL_FILE, Config.AI_TRAINING_DATA_FILE, Config.AI_SCRATCH_FILE):
            local_path = os.path.join(Config.LOG_DIR, name)
            remote_path = os.path.join(src_dir, name)
            if (not os.path.exists(local_path)) and os.path.exists(remote_path):
                shutil.copy2(remote_path, local_path)
                log.info(f"♻️ [USB복원] 로컬에 없던 {name} 을(를) USB({src_dir})에서 복원했습니다.")
    except Exception as e:
        log.error(f"⚠️ [USB복원실패] {e}")

# ============================================================
# 3. ★ 구글 뉴스 RSS + pykrx 섹터 수집 모듈
# ============================================================
class NewsSectorCollector:
    CODE_TO_NAME = {
        "005930": "삼성전자", "000660": "SK하이닉스", "373220": "LG에너지솔루션",
        "207940": "삼성바이오로직스", "005380": "현대차", "000270": "기아",
        "068270": "셀트리온", "035420": "NAVER", "051910": "LG화학",
        "006400": "삼성SDI", "035720": "카카오", "105560": "KB금융",
        "055550": "신한지주", "086790": "하나금융지주", "316140": "우리금융지주",
        "015760": "한국전력", "032830": "삼성생명", "017670": "SK텔레콤",
        "030200": "KT", "033780": "KT&G", "011200": "HMM",
        "034730": "SK", "003670": "포스코퓨처엠", "096770": "SK이노베이션",
        "010130": "고려아연", "012330": "현대모비스", "066570": "LG전자",
        "003550": "LG", "018260": "삼성에스디에스", "009150": "삼성전기",
        "011070": "LG이노텍", "097950": "CJ제일제당", "271560": "오리온",
        "004370": "농심", "000080": "하이트진로", "282330": "BGF리테일",
        "139480": "이마트", "023530": "롯데쇼핑", "069960": "현대백화점",
        "161390": "한국타이어앤테크놀로지", "002790": "아모레G",
        "090430": "아모레퍼시픽", "051900": "LG생활건강", "010140": "삼성중공업",
        "042660": "한화오션", "009540": "HD한국조선해양", "329180": "HD현대중공업",
        "267250": "HD현대", "064350": "현대로템", "047810": "한국항공우주",
        "012450": "한화에어로스페이스", "272210": "한화시스템", "034020": "두산에너빌리티",
        "241560": "두산밥캣", "000150": "두산", "006260": "LS",
        "229640": "LS에코에너지", "001040": "CJ", "001570": "금양",
    }

    SECTOR_INDEX_CODES = {
        "1005": "섬유의복", "1006": "화학", "1007": "제약",
        "1008": "전기전자", "1009": "운수장비", "1010": "유통업",
        "1011": "전기가스업", "1012": "건설업", "1013": "운수창고업",
        "1014": "통신업", "1015": "금융업", "1016": "은행",
        "1017": "증권", "1018": "보험", "1019": "서비스업",
        "1020": "제조업", "1024": "철강금속", "1025": "보험",
        "1026": "서비스업", "1027": "제조업",
    }

    def __init__(self):
        self._sector_cache = {}
        self._news_cache = {}
        self._cache_ttl = Config.SECTOR_CACHE_TTL
        self._kosdaq_set = set()
        self._kosdaq_set_ts = 0.0

    def get_stock_name(self, code: str) -> str:
        code = code[1:] if code.startswith("A") else code
        if code in self.CODE_TO_NAME:
            return self.CODE_TO_NAME[code]
        if PYKRX_IMPORT_OK:
            try:
                name = pykrx_stock.get_market_ticker_name(code)
                if name:
                    self.CODE_TO_NAME[code] = name
                    return name
            except Exception:
                pass
        return code

    def get_news(self, code: str, stock_name: str) -> list:
        if not NEWS_IMPORT_OK:
            return []
        if not Config.NEWS_RSS_ENABLED:
            return []

        now = time.time()
        cache_key = code
        if cache_key in self._news_cache:
            news_list, cache_time = self._news_cache[cache_key]
            if now - cache_time < self._cache_ttl:
                return news_list

        try:
            query = urllib.parse.quote(stock_name)
            url = f"https://news.google.com/rss/search?q={query}&hl=ko&gl=KR&ceid=KR:ko"
            request = urllib.request.Request(url)
            request.add_header(
                "User-Agent",
                "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36"
            )
            with urllib.request.urlopen(request, timeout=Config.NEWS_RSS_TIMEOUT) as response:
                rescode = response.getcode()
                if rescode != 200:
                    log.warning(f"⚠️ [뉴스RSS실패] {code} rescode:{rescode}")
                    return []
                response_body = response.read().decode("utf-8", errors="ignore")
            root = ET.fromstring(response_body)
            news_list = []
            for item in root.findall(".//item"):
                title = item.findtext("title", "").strip()
                title = title.replace("<b>", "").replace("</b>", "")
                title = title.replace("&quot;", '"').replace("&amp;", "&")
                title = title.replace("&lt;", "<").replace("&gt;", ">")
                if title:
                    news_list.append(title)
                if len(news_list) >= Config.NEWS_DISPLAY:
                    break
            self._news_cache[cache_key] = (news_list, now)
            log.debug(f"📰 [뉴스RSS수집] {code} {stock_name} 뉴스 {len(news_list)}건")
            return news_list
        except Exception as e:
            log.warning(f"⚠️ [뉴스RSS오류] {code}: {e}")
            return []

    def _is_kosdaq(self, code: str) -> bool:
        if not PYKRX_IMPORT_OK:
            return False
        now = time.time()
        need_refresh = (now - self._kosdaq_set_ts > 6 * 3600) or (not self._kosdaq_set and now - self._kosdaq_set_ts > 600)
        if need_refresh:
            self._kosdaq_set_ts = now
            try:
                today = datetime.now().strftime("%Y%m%d")
                lst = pykrx_stock.get_market_ticker_list(today, market="KOSDAQ")
                if lst:
                    self._kosdaq_set = set(lst)
            except Exception as e:
                log.debug(f"⚠️ [코스닥목록조회오류] {e}")
        return code in self._kosdaq_set

    def get_sector_info(self, code: str) -> dict:
        if not PYKRX_IMPORT_OK or not Config.PYKRX_ENABLED:
            return {"sector": "알수없음", "sector_change": 0.0}

        now = time.time()
        if code in self._sector_cache:
            cached = self._sector_cache[code]
            if now - cached[2] < self._cache_ttl:
                return {"sector": cached[0], "sector_change": cached[1]}

        try:
            today = datetime.now().strftime("%Y%m%d")
            yesterday = (datetime.now() - timedelta(days=1)).strftime("%Y%m%d")
            market_name = "KOSDAQ" if self._is_kosdaq(code) else "KOSPI"
            index_label = "코스닥" if market_name == "KOSDAQ" else "코스피"
            market_df = pykrx_stock.get_index_price_change(yesterday, today, market_name)
            market_change = 0.0
            if not market_df.empty:
                try:
                    market_change = float(market_df.loc[index_label].get("등락률", 0.0))
                except Exception:
                    market_change = float(market_df.iloc[0].get("등락률", 0.0))
            label = f"{market_name} 시장지수(업종정보 아님)"
            result = {"sector": label, "sector_change": market_change}
            self._sector_cache[code] = (label, market_change, now)
            return result
        except Exception as e:
            log.debug(f"⚠️ [섹터조회오류] {code}: {e}")
            return {"sector": "알수없음", "sector_change": 0.0}

    def collect_context(self, code: str) -> dict:
        code = code[1:] if code.startswith("A") else code
        stock_name = self.get_stock_name(code)
        news = self.get_news(code, stock_name)
        sector = self.get_sector_info(code)
        return {
            "stock_name": stock_name,
            "news": news,
            "sector": sector.get("sector", "알수없음"),
            "sector_change": sector.get("sector_change", 0.0),
        }

news_collector = NewsSectorCollector()

# ============================================================
# 4. ★ Gemini 2차 판단 스레드
# ============================================================
class GeminiDecisionThread(QThread):
    decision_ready = pyqtSignal(str, bool, str)

    # ★수정(v23.0.10): gemini-3.8-flash / gemini-3.7-flash 제거 (호출 제한 대응) → 3.5 계열부터 시도
    FALLBACK_MODELS = ["gemini-3.5-flash-lite", "gemini-3.5-flash", "gemini-3.1-flash-lite"]

    def __init__(self, api_key: str):
        super().__init__()
        self._client = None
        # ★수정(v23.0.11): 키 형식 검사 완화 — "AIzaSy" 접두사 강제 제거 (신형 AQ. 시작 키 허용)
        #   (기존: if GEMINI_IMPORT_OK and api_key and api_key.startswith("AIzaSy"):)
        api_key = str(api_key or "").strip()
        if GEMINI_IMPORT_OK and len(api_key) > 20 and not api_key.startswith("여기에"):
            try:
                from google.genai import types as _genai_types
                _http_opts = _genai_types.HttpOptions(
                    timeout=int(Config.GEMINI_HTTP_TIMEOUT_SECONDS * 1000)
                )
                self._client = genai.Client(api_key=api_key, http_options=_http_opts)
            except Exception as _e:
                print(f"⚠️ [Gemini HTTP옵션 설정 실패] 기본값 사용: {_e}")
                try:
                    self._client = genai.Client(api_key=api_key)
                except Exception as _e2:
                    print(f"⚠️ [Gemini 클라이언트 초기화 실패] {_e2}")

        _qwen_key = str(Config.QWEN_API_KEY or "").strip()
        self._qwen_ready = bool(
            Config.QWEN_ENABLED and _qwen_key and len(_qwen_key) > 20
            and not _qwen_key.endswith("여기에_OpenRouter_키_입력")
            and _qwen_key.startswith(("sk-or-", "gsk_", "sk-"))
            and Config.QWEN_BASE_URL and Config.QWEN_MODEL
        )
        if self._qwen_ready and self._client is not None:
            log.info(f"🤖 [AI판단] Qwen3 1차 → Gemini 폴백 활성화 (모델:{Config.QWEN_MODEL})")
        elif self._qwen_ready:
            log.info("🤖 [AI판단] Qwen3 단독모드 (Gemini 미설정)")
        elif self._client is not None:
            log.info("🤖 [AI판단] Gemini 단독모드 (Qwen3 미설정)")
        else:
            log.warning("⚠️ [AI판단] Qwen3/Gemini API 키 설정 필요 → MLP만으로 매수 판단")
        self._queue = Queue()
        self._running = True

    def _call_qwen(self, prompt: str, timeout: float) -> str:
        import urllib.request as _urllib_request
        _qwen_key = str(Config.QWEN_API_KEY or "").strip()
        body = json.dumps({
            "model": Config.QWEN_MODEL,
            "messages": [{"role": "user", "content": prompt}],
            "response_format": {"type": "json_object"},
            "temperature": 0.2,
        }).encode("utf-8")
        headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {_qwen_key}",
        }
        if "openrouter.ai" in Config.QWEN_BASE_URL:
            headers["HTTP-Referer"] = "https://localhost"
            headers["X-Title"] = "NoConditionHunter"
        req = _urllib_request.Request(
            f"{Config.QWEN_BASE_URL.rstrip('/')}/chat/completions",
            data=body, method="POST", headers=headers
        )
        with _urllib_request.urlopen(req, timeout=max(1.0, float(timeout))) as response:
            payload = json.loads(response.read().decode("utf-8", errors="replace"))
        content = payload["choices"][0]["message"]["content"]
        if not isinstance(content, str) or not content.strip():
            raise ValueError("Qwen 응답 content가 비어 있습니다.")
        return content

    @staticmethod
    def _parse_ai_decision(text: str) -> tuple:
        if not isinstance(text, str) or not text.strip():
            raise ValueError("AI 응답이 비어 있습니다.")
        text = text.strip()
        if "```" in text:
            for part in text.split("```"):
                candidate = part.strip()
                if candidate.lower().startswith("json"):
                    candidate = candidate[4:].strip()
                if candidate.startswith("{") and candidate.endswith("}"):
                    text = candidate
                    break
        data = json.loads(text)
        if not isinstance(data, dict) or not isinstance(data.get("approved"), bool):
            raise ValueError("AI 응답에 boolean approved 필드가 없습니다.")
        return data["approved"], str(data.get("reason", ""))[:70]

    def request(self, code: str, context: dict):
        self._queue.put((code, context))

    def stop(self):
        self._running = False

    def run(self):
        while self._running:
            try:
                code, ctx = self._queue.get(timeout=0.5)
            except Empty:
                continue
            try:
                approved, reason = self._judge(code, ctx)
                self.decision_ready.emit(code, approved, reason)
            except Exception as e:
                log.error(f"⚠️ [Gemini스레드오류] {code}: {e}")
                if Config.GEMINI_FAIL_REJECT:
                    self.decision_ready.emit(code, False, "AI오류-기본거부")
                else:
                    self.decision_ready.emit(code, True, "AI오류-기본통과")

    # ★수정(v23.1.1): 뉴스/pykrx 섹터 수집을 별도 스레드로 실행하고 최대 GEMINI_CONTEXT_TIMEOUT_SECONDS 만 대기
    #   (기존: collect_context 의 pykrx 조회가 무타임아웃으로 최대 100초 이상 블로킹 → Gemini 25초 데드라인 초과로 AI 판단 폐기)
    #   시간 초과 시 뉴스/섹터 없이(종목명은 내장 사전에서만 조회) 판단을 계속 진행한다.
    def _collect_context_safe(self, code: str) -> dict:
        max_wait = max(0.5, float(Config.GEMINI_CONTEXT_TIMEOUT_SECONDS))
        result = {}

        def _worker():
            try:
                result["v"] = news_collector.collect_context(code)
            except Exception as e:
                result["e"] = e

        t = threading.Thread(target=_worker, daemon=True)
        t.start()
        t.join(max_wait)
        if "v" in result:
            return result["v"]
        if "e" in result:
            log.warning(f"⚠️ [뉴스/섹터수집-오류] {code}: {result['e']} → 뉴스/섹터 없이 판단 진행")
        else:
            log.warning(f"⏱️ [뉴스/섹터수집-타임아웃] {code} {max_wait:.1f}초 초과 → 뉴스/섹터 없이 판단 진행")
        clean_code = code[1:] if code.startswith("A") else code
        return {
            "stock_name": news_collector.CODE_TO_NAME.get(clean_code, clean_code),
            "news": [],
            "sector": "알수없음",
            "sector_change": 0.0,
        }

    def _judge(self, code: str, ctx: dict) -> tuple:
        deadline_ts = time.time() + Config.GEMINI_TIMEOUT_SECONDS - Config.GEMINI_DEADLINE_MARGIN_SECONDS

        # ★수정(v23.1.1): news_collector.collect_context(code) 직접 호출 → 타임아웃 적용 버전으로 교체
        extra = self._collect_context_safe(code)
        news_text = ""
        if extra["news"]:
            news_text = "\n".join([f"  - {n}" for n in extra["news"][:5]])
        else:
            news_text = "  (수집된 뉴스 없음)"

        sector_text = f"{extra['sector']} ({extra['sector_change']:+.2f}%)"

        prompt = f"""당신은 한국 주식 단타 매매의 2차 판단 AI입니다.
1차 MLP 필터를 통과한 매수 신호에 대해 최종 승인/거부를 판단하세요.

[종목] {code} ({extra['stock_name']})
[현재가] {ctx['price']:,}원
[1분봉 시가 대비 등락률] {ctx['open_rate']:+.2f}% ({ctx.get('rate_basis', '')})
[1분봉 거래량비율] {ctx.get('volume_ratio_1m', 0.0):.1f}% (매수 필터 기준 120% 이상)

[시장 상황]
  시장지수: {sector_text}

[최근 뉴스]
{news_text}

[MLP 9피처 - 정규화 값]
체결강도: {ctx['power']:.2f} (1.0=중립, 높을수록 매수우위)
5초거래대금: {ctx['amt_5s']:.2f} (1.0=5000만원 기준)
호가비(매도/매수): {ctx['quote']:.2f}
시가등락률: {ctx['op_rate']:.2f}
MA7이격: {ctx['ma_gap']:.2f}
OBV기울기: {ctx['obv']:.3f} (-1~1)
ADX: {ctx['adx']:.3f}
DMI차: {ctx['dmi']:.3f}
ATR비율: {ctx['atr']:.3f}

[서지 신호 정보]
서지배율: {ctx['surge_ratio']:.1f}x
5초대금: {ctx['surge_value']:,.0f}원
매수비율: {ctx['buy_ratio']:.2f}
모멘텀스코어: {ctx['momentum']:.3f}
신호지속: {ctx['signal_streak']}틱

[1차 MLP 확신도] {ctx['confidence']:.1f}%

[판단 기준]
- 위 뉴스가 이 종목에 호재인지 악재인지 판단
- 시장지수 흐름이 매수에 유리한지 불리한지 판단
- 이 신호가 펌프앤덤프(고점 설거지) 패턴일 가능성은?
- 과열 진입으로 되돌림 위험이 큰가?
- 추세 지속 가능성이 매수 승인을 정당화하는가?
- 손익비 관점에서 승인할 만한 신호인가?

JSON으로만 답변하세요:
{{"approved": true 또는 false, "reason": "이유 30자 이내"}}"""

        # ★ 1차: Qwen3 판단. 실패/타임아웃/응답형식 오류 시 Gemini로 폴백
        if self._qwen_ready:
            remain = deadline_ts - time.time()
            qwen_timeout = max(
                1.0,
                min(
                    Config.QWEN_TIMEOUT_SECONDS,
                    remain - Config.GEMINI_HTTP_TIMEOUT_SECONDS - Config.GEMINI_DEADLINE_MARGIN_SECONDS
                )
            )
            try:
                qwen_text = self._call_qwen(prompt, qwen_timeout)
                approved, reason = self._parse_ai_decision(qwen_text)
                reason = f"[QWEN]{reason}"
                log.info(f"🔶 [Qwen3 1차 판단] {code} 승인:{approved} | {reason}")
                return approved, reason
            except Exception as e:
                log.warning(f"⚠️ [Qwen3 실패 → Gemini 폴백] {code} | {type(e).__name__}: {e}")

        # ★ 2차: Gemini 폴백 (기존 모델 순서 및 판단 로직 유지)
        last_err = None
        if self._client is None:
            log.warning(f"⚠️ [Gemini 폴백 불가] {code} | Gemini API 키/import 확인 필요")
        for model in self.FALLBACK_MODELS if self._client is not None else []:
            if time.time() + Config.GEMINI_HTTP_TIMEOUT_SECONDS > deadline_ts:
                log.warning(f"⏱️ [Gemini데드라인-모델시도중단] {code} → [{model}] 이후 시도 생략")
                break
            try:
                resp = self._client.models.generate_content(
                    model=model, contents=prompt
                )
                # ★수정(v23.0.11): 엄격 파서 사용 — approved 필드가 없으면 기본 승인(True)되던 버그 수정
                #   (기존: data.get("approved", True) 로 필드 누락 시 매수 승인됨)
                #   파싱 실패(ValueError/JSONDecodeError)는 아래 except Exception 에서 잡혀 다음 모델로 넘어감
                approved, reason = self._parse_ai_decision(resp.text)
                return approved, reason
            except genai_errors.ServerError as e:
                if e.code == 503:
                    log.warning(f"[{model}] 503 과부하 → 다음 모델")
                    last_err = e
                    continue
                raise
            except Exception as e:
                log.warning(f"[{model}] 오류: {e}")
                last_err = e
                continue
        log.error(f"⚠️ [Gemini전체실패] {code} | last_err:{last_err}")
        if Config.GEMINI_FAIL_REJECT:
            return False, "AI전체실패-기본거부"
        return True, "AI전체실패-기본통과"

# ============================================================
# 5. AI NEURAL NETWORK
# ============================================================
class PureNeuralNetwork:
    def __init__(self, input_dim=9, hidden_dim=14):
        random.seed(42)
        self.input_dim = input_dim
        self.hidden_dim = hidden_dim
        self.w1 = [[random.gauss(0, 0.5) for _ in range(hidden_dim)] for _ in range(input_dim)]
        self.b1 = [0.0] * hidden_dim
        self.w2 = [random.gauss(0, 0.5) for _ in range(hidden_dim)]
        self.b2 = 0.0

    def sigmoid(self, x):
        return 1.0 / (1.0 + math.exp(-max(min(x, 15.0), -15.0)))

    def _forward(self, features):
        hidden = []
        for j in range(self.hidden_dim):
            z = sum(features[i] * self.w1[i][j] for i in range(self.input_dim)) + self.b1[j]
            hidden.append(math.tanh(z))
        out_z = sum(hidden[j] * self.w2[j] for j in range(self.hidden_dim)) + self.b2
        pred = self.sigmoid(out_z)
        return hidden, pred

    def predict_proba(self, features):
        _, pred = self._forward(features)
        return pred * 100.0

    def train_step(self, features, target, lr=0.05):
        hidden, pred = self._forward(features)
        d_out = (pred - target) * pred * (1.0 - pred)
        old_w2 = list(self.w2)
        for j in range(self.hidden_dim):
            self.w2[j] -= lr * d_out * hidden[j]
        self.b2 -= lr * d_out
        for j in range(self.hidden_dim):
            d_hidden = d_out * old_w2[j] * (1.0 - hidden[j] ** 2)
            for i in range(self.input_dim):
                self.w1[i][j] -= lr * d_hidden * features[i]
            self.b1[j] -= lr * d_hidden
        return pred

    def train_batch(self, dataset, epochs=15, lr=0.03):
        data = list(dataset)
        for _ in range(epochs):
            random.shuffle(data)
            for feats, target in data:
                self.train_step(feats, target, lr=lr)

    def evaluate_accuracy(self, dataset):
        if not dataset: return None
        correct = 0
        for feats, target in dataset:
            pred = self.predict_proba(feats) / 100.0
            pred_label = 1.0 if pred >= 0.5 else 0.0
            if pred_label == target: correct += 1
        return correct / len(dataset)

    def clone(self):
        return copy.deepcopy(self)

def _generate_synthetic_bootstrap_dataset(n=3000):
    dataset = []
    for _ in range(n):
        power_f = random.uniform(0.8, 2.2)
        amt_5s_f = random.uniform(0.1, 1.6)
        quote_f = random.uniform(0.5, 3.5)
        open_rate_f = random.uniform(-0.2, 0.8)
        ma_gap_f = random.uniform(-0.3, 0.3)
        obv_slope_f = random.uniform(-1.0, 1.0)
        adx_f = random.uniform(0.0, 0.6)
        dmi_diff_f = random.uniform(-0.4, 0.4)
        atr_ratio_f = random.uniform(0.0, 1.0)
        score = 0
        if power_f >= 1.15: score += 20
        if amt_5s_f >= 0.5: score += 15
        if quote_f >= 1.2: score += 15
        if open_rate_f > 0: score += 10
        if ma_gap_f > 0: score += 15
        if obv_slope_f > 0: score += 10
        if adx_f >= 0.20: score += 10
        if dmi_diff_f > 0: score += 5
        target = 1.0 if score >= 60 else 0.0
        dataset.append(([power_f, amt_5s_f, quote_f, open_rate_f, ma_gap_f, obv_slope_f, adx_f, dmi_diff_f, atr_ratio_f], target))
    return dataset

def train_ai_brain():
    random.seed(42)
    dataset = _generate_synthetic_bootstrap_dataset(3000)
    model = PureNeuralNetwork(Config.AI_INPUT_DIM, Config.AI_HIDDEN_DIM)
    model.train_batch(dataset, epochs=25, lr=0.03)
    log.info("🧠 [AI초기화] 기본 부트스트랩 완료 (실제 시장 데이터 유입 대기)")
    return model

class AITrainingDataStore:
    def __init__(self):
        os.makedirs(Config.LOG_DIR, exist_ok=True)
        self.file_path = os.path.join(Config.LOG_DIR, Config.AI_TRAINING_DATA_FILE)
        self.samples = []
        self._load()

    def _load(self):
        loaded = None
        loaded_from = None
        for path in (self.file_path, self.file_path + ".bak"):
            try:
                if os.path.exists(path):
                    with open(path, "rb") as f:
                        loaded = pickle.load(f)
                    loaded_from = path
                    break
            except Exception as e:
                log.error(f"AI 학습데이터 로드 실패({os.path.basename(path)}): {e}")
                loaded = None
        try:
            if loaded is None:
                if os.path.exists(self.file_path):
                    corrupt_path = f"{self.file_path}.corrupt_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
                    try:
                        os.replace(self.file_path, corrupt_path)
                        log.error(f"⚠️ [AI학습데이터-손상보존] 복구 불가 → {corrupt_path} 로 보존하고 새로 시작")
                    except Exception as e2:
                        log.error(f"⚠️ [AI학습데이터-손상보존실패] {e2}")
                self.samples = []
                return
            valid = [(feats, label) for feats, label in loaded if len(feats) == Config.AI_INPUT_DIM]
            self.samples = valid[-Config.AI_MAX_DATASET_SIZE:]
            if loaded_from and loaded_from.endswith(".bak"):
                log.warning(f"♻️ [AI학습데이터-.bak복구] 본 파일 대신 백업본에서 {len(self.samples)}건 복구")
            log.info(f"📚 [AI학습데이터] 기존 실제 시장 데이터 {len(self.samples)}건 로드 완료")
        except Exception as e:
            log.error(f"AI 학습데이터 로드 실패: {e}")
            self.samples = []

    def add_sample(self, features, label):
        if not features: return
        self.samples.append((list(features), float(label)))
        if len(self.samples) > Config.AI_MAX_DATASET_SIZE:
            self.samples = self.samples[-Config.AI_MAX_DATASET_SIZE:]
        self._save()

    def _save(self):
        try:
            atomic_pickle_dump(self.samples, self.file_path)
        except Exception as e:
            log.error(f"AI 학습데이터 저장 실패: {e}")

    def __len__(self): return len(self.samples)

# ============================================================
# 6. STATE MANAGER
# ============================================================
class StateManager:
    @staticmethod
    def save(engine):
        data = {
            "portfolio": {k: v.to_dict() for k, v in engine.portfolio.items()},
            "failed_codes": list(engine.failed_codes),
            "stats": engine.stats,
            "order_num": engine.order.order_num,
            "prev_close_cache": {k: (v[0], v[1]) for k, v in engine.prev_close_cache.items()},
            "daily_order_count": engine.daily_order_count,
            "daily_order_date": engine.daily_order_date.isoformat(),
            "bought_codes": list(engine.bought_codes),
            "force_sell_done_date": engine._force_sell_done_date.isoformat() if engine._force_sell_done_date else None,
        }
        try:
            atomic_pickle_dump(data, Config.STATE_FILE)
            log.info(f"✅ 상태 저장 (포트: {len(engine.portfolio)}, 재매수금지: {len(engine.bought_codes)})")
        except Exception as e:
            log.error(f"❌ 저장 실패: {e}")

    @staticmethod
    def load(engine):
        if not os.path.exists(Config.STATE_FILE): return False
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
            engine.stats = data.get("stats", {
                "total_trades": 0, "total_profit_krw": 0,
                "wins": 0, "losses": 0, "pnl": 0.0,
                "win_sum": 0.0, "loss_sum": 0.0,
                "max_profit": -9999.0, "max_loss": 9999.0,
                "raw_wins": 0, "raw_losses": 0, "raw_pnl": 0.0,
                "raw_win_sum": 0.0, "raw_loss_sum": 0.0,
                "raw_max_profit": -9999.0, "raw_max_loss": 9999.0,
            })
            engine.order.order_num = data.get("order_num", 1)
            prev_data = data.get("prev_close_cache", {})
            today_prep_ts = datetime.now().replace(
                hour=8, minute=30, second=0, microsecond=0
            ).timestamp()
            restored_prev = 0
            dropped_prev = 0
            for k, v in prev_data.items():
                if isinstance(v, tuple) and len(v) == 2:
                    cached_price, cached_time = v
                    if cached_time >= today_prep_ts:
                        engine.prev_close_cache[k] = (cached_price, cached_time)
                        restored_prev += 1
                    else:
                        dropped_prev += 1
                else:
                    dropped_prev += 1
            if dropped_prev or restored_prev:
                log.info(f"🧹 [전일종가캐시정리] 이전 세션 캐시 {dropped_prev}건 폐기, 오늘 {restored_prev}건 유지")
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
            fs_date_str = data.get("force_sell_done_date")
            if fs_date_str:
                try:
                    engine._force_sell_done_date = datetime.fromisoformat(fs_date_str).date()
                except:
                    engine._force_sell_done_date = None
            else:
                engine._force_sell_done_date = None
            log.info(f"✅ 상태 복구 (포트: {len(engine.portfolio)}, 재매수금지: {len(engine.bought_codes)})")
            return True
        except Exception as e:
            log.error(f"❌ 복구 실패: {e}")
            return False

# ============================================================
# 7. POSITION
# ============================================================
class Position:
    def __init__(self, code):
        self.code = code
        self.entries = []
        self.total_qty = 0
        self.avg_price = 0.0
        self.entry_time = time.time()
        self.order_no = None
        self.entry_price = 0.0
        self.sell_entries = []
        self.sell_filled_qty = 0

        self.highest_price = 0.0
        self.is_selling = False
        self.exit_reason = "정상청산"

        self.entry_feats = None

        self.exit_stage = 0
        self.exit_order_no = ""
        self.exit_order_qty = 0
        self.exit_order_unfilled_qty = 0
        self.exit_order_sent_time = 0.0
        self.exit_cancel_pending = False
        self.exit_cancel_sent_time = 0.0
        self.exit_upgrade_target_stage = 0

        self.exit_send_failed = False
        self.exit_last_retry_time = 0.0
        self.exit_trigger_price = 0.0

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
            "code": self.code, "entries": self.entries,
            "total_qty": self.total_qty, "avg_price": self.avg_price,
            "entry_time": self.entry_time,
            "order_no": self.order_no,
            "entry_price": self.entry_price,
            "sell_entries": self.sell_entries,
            "sell_filled_qty": self.sell_filled_qty,
            "highest_price": self.highest_price,
            "is_selling": self.is_selling,
            "exit_reason": self.exit_reason,
            "exit_stage": self.exit_stage,
            "exit_order_no": self.exit_order_no,
            "exit_order_qty": self.exit_order_qty,
            "exit_order_unfilled_qty": self.exit_order_unfilled_qty,
            "exit_order_sent_time": self.exit_order_sent_time,
            "exit_cancel_pending": self.exit_cancel_pending,
            "exit_cancel_sent_time": self.exit_cancel_sent_time,
            "exit_upgrade_target_stage": self.exit_upgrade_target_stage,
            "exit_send_failed": self.exit_send_failed,
            "exit_last_retry_time": self.exit_last_retry_time,
            "exit_trigger_price": self.exit_trigger_price,
            "entry_feats": self.entry_feats,
        }

    def from_dict(self, d):
        self.entries = d.get("entries", [])
        self.total_qty = d.get("total_qty", 0)
        self.avg_price = d.get("avg_price", 0.0)
        self.entry_time = d.get("entry_time", time.time())
        self.order_no = d.get("order_no", None)
        self.entry_price = d.get("entry_price", 0.0)
        self.sell_entries = d.get("sell_entries", [])
        self.sell_filled_qty = d.get("sell_filled_qty", 0)
        self.highest_price = d.get("highest_price", 0.0)
        self.is_selling = d.get("is_selling", False)
        self.exit_reason = d.get("exit_reason", "정상청산")
        self.exit_stage = d.get("exit_stage", 0)
        self.exit_order_no = d.get("exit_order_no", "")
        self.exit_order_qty = d.get("exit_order_qty", 0)
        self.exit_order_unfilled_qty = d.get("exit_order_unfilled_qty", 0)
        self.exit_order_sent_time = d.get("exit_order_sent_time", 0.0)
        self.exit_cancel_pending = d.get("exit_cancel_pending", False)
        self.exit_cancel_sent_time = d.get("exit_cancel_sent_time", 0.0)
        self.exit_upgrade_target_stage = d.get("exit_upgrade_target_stage", 0)
        self.exit_send_failed = d.get("exit_send_failed", False)
        self.exit_last_retry_time = d.get("exit_last_retry_time", 0.0)
        self.exit_trigger_price = d.get("exit_trigger_price", 0.0)
        self.entry_feats = d.get("entry_feats", None)
        self._update_avg()

# ============================================================
# 8. MACD
# ============================================================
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
                self.ema_slow = sum(self._init_buf[-self.slow:]) / self.slow
                self.ema_fast = sum(self._init_buf[-self.fast:]) / self.fast
                self.macd_line = self.ema_fast - self.ema_slow
                self.ema_signal = self.macd_line
                self._initialized = True
            return
        self.ema_fast = self.ema_fast * (1 - self.k_fast) + price * self.k_fast
        self.ema_slow = self.ema_slow * (1 - self.k_slow) + price * self.k_slow
        self.macd_line = self.ema_fast - self.ema_slow
        self.ema_signal = self.ema_signal * (1 - self.k_signal) + self.macd_line * self.k_signal
        self.histogram = self.macd_line - self.ema_signal

    @property
    def is_ready(self): return self._initialized

    def is_rising(self) -> bool:
        return self.histogram > 0 and self.histogram > self.prev_histogram

# ============================================================
# 9. STOCK
# ============================================================
class Stock:
    __slots__ = (
        "code", "ticks",
        "ohlc_1m", "ohlc_3m", "ohlc_5m",
        "last_bucket_1m", "last_bucket_3m", "last_bucket_5m",
        "_new_1m_bar", "_new_3m_bar", "_new_5m_bar",
        "ma_3m", "ma_long_3m",
        "obv_3m", "obv_3m_prev", "obv_3m_history",
        "_obv_calculated_this_bar",
        "power_1m_history", "power_sum", "power_count",
        "vol_5s", "window_5s",
        "last_close", "last_volume",
        "amt_5s", "rate_5s",
        "dmi_plus_3m", "dmi_minus_3m", "adx_3m", "adx_3m_history",
        "amt_history",
        "ask_price", "bid_price",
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
        "ask1_price", "ask1_volume",
        "ask2_volume",
        "ask3_volume",
        "last_tick_ts",
        "last_quote_ts",
        "_last_power",
        "_momentum_buffer",
        "bid1_price", "bid1_volume",
        "ohlc_sec", "last_bucket_sec", "ma_sec",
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
        self.ohlc_sec = deque(maxlen=200)
        self.last_bucket_sec = -1
        self.ma_sec = 0.0

    def load_initial_bars(self, bars_1m):
        if not bars_1m:
            return
        self.ohlc_1m.clear()
        valid_bars = []
        for b in bars_1m:
            if (b.get("open", 0) > 0 and
                b.get("high", 0) > 0 and
                b.get("low", 0) > 0 and
                b.get("close", 0) > 0):
                valid_bars.append(b)
        if not valid_bars:
            log.warning(f"⚠️ [초기데이터-무효] {self.code} 유효한 봉이 없음")
            return
        for b in valid_bars[-Config.INIT_BARS_1M:]:
            self.ohlc_1m.append({
                "o": b["open"], "h": b["high"], "l": b["low"], "c": b["close"],
                "v": b["volume"] if b.get("volume", 0) > 0 else 1,
                "date": str(b.get("date", "")),
                "time": str(b.get("time", "")),
            })
        self._rebuild_3m_from_1m()
        for bar in self.ohlc_1m:
            self.macd_calc.update(bar["c"])
        atr_val = self.calc_atr(10)
        if atr_val > 0:
            self.atr_history.append(atr_val)
        self._calc_indicators_3m()
        self._init_done = True
        self.bar_3m_start_ts = time.time() - Config.BAR_SECONDS_3M
        log.info(f"📥 [초기데이터] {self.code} 1분봉 {len(self.ohlc_1m)}개, 3분봉 {len(self.ohlc_3m)}개 로드 완료")

    def _rebuild_3m_from_1m(self):
        if len(self.ohlc_1m) < 3:
            return
        bars_1m = list(self.ohlc_1m)
        new_3m = []
        for i in range(0, len(bars_1m) - 2, 3):
            group = bars_1m[i:i+3]
            if len(group) == 3:
                o = group[0]['o']
                h = max(b['h'] for b in group)
                l = min(b['l'] for b in group)
                c = group[-1]['c']
                v = sum(b['v'] for b in group)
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

    def update_amt_history(self, ts, delta_amt):
        if delta_amt > 0:
            self.amt_history.append((ts, delta_amt))
        cutoff = ts - 300
        while self.amt_history and self.amt_history[0][0] < cutoff:
            self.amt_history.popleft()

    def update_window_5s(self, ts, price, delta_amt):
        try:
            self.window_5s.append((ts, price, delta_amt))
            while self.window_5s and ts - self.window_5s[0][0] > 5.0:
                self.window_5s.popleft()
            if len(self.window_5s) >= 2:
                self.amt_5s = sum(item[2] for item in self.window_5s)
                base_price = self.window_5s[0][1]
                last_price = self.window_5s[-1][1]
                self.rate_5s = ((last_price - base_price) / base_price * 100) if base_price > 0 else 0.0
            else:
                self.amt_5s = 0
                self.rate_5s = 0.0
            if self.amt_5s > 0:
                self.vol_5s.append(self.amt_5s)
        except:
            self.amt_5s = 0
            self.rate_5s = 0.0

    def update_ohlc_sec(self, ts, price, delta_vol):
        tf = Config.ENTRY_MA_TF_SEC
        if tf <= 0:
            return
        bucket = int(ts // tf)
        if not self.ohlc_sec:
            self.ohlc_sec.append({"o": price, "h": price, "l": price, "c": price, "v": delta_vol})
            self.last_bucket_sec = bucket
            return
        cur = self.ohlc_sec[-1]
        if bucket == self.last_bucket_sec:
            cur["c"] = price
            cur["h"] = max(cur["h"], price)
            cur["l"] = min(cur["l"], price)
            cur["v"] += delta_vol
        else:
            self.ohlc_sec.append({"o": price, "h": price, "l": price, "c": price, "v": delta_vol})
            self.last_bucket_sec = bucket
            bars = list(self.ohlc_sec)
            if len(bars) >= Config.ENTRY_MA_PERIOD_SEC:
                self.ma_sec = sum(b['c'] for b in bars[-Config.ENTRY_MA_PERIOD_SEC:]) / Config.ENTRY_MA_PERIOD_SEC
            else:
                self.ma_sec = 0.0

    def _update_ohlc(self, bucket, price, delta_vol, ohlc_deque, last_bucket):
        if not ohlc_deque:
            ohlc_deque.append({"o": price, "h": price, "l": price, "c": price, "v": delta_vol})
            return bucket, True
        cur = ohlc_deque[-1]
        if bucket == last_bucket:
            cur["c"] = price
            cur["h"] = max(cur["h"], price)
            cur["l"] = min(cur["l"], price)
            cur["v"] += delta_vol
            return bucket, False
        else:
            ohlc_deque.append({"o": price, "h": price, "l": price, "c": price, "v": delta_vol})
            return bucket, True

    def update_ohlc(self, bucket_1m, price, delta_vol, ts=None):
        prev_1m = self.last_bucket_1m
        self.last_bucket_1m, self._new_1m_bar = self._update_ohlc(
            bucket_1m, price, delta_vol, self.ohlc_1m, self.last_bucket_1m)
        if self.ohlc_1m and ts is not None:
            try:
                bar_dt = datetime.fromtimestamp(ts)
                self.ohlc_1m[-1]["date"] = bar_dt.strftime("%Y%m%d")
                self.ohlc_1m[-1]["time"] = bar_dt.strftime("%H%M%S")
            except Exception as e:
                log.debug(f"⚠️ [1분봉시간메타오류] {self.code}: {e}")
        if self._new_1m_bar and prev_1m != -1:
            self._finalize_1m()
        bucket_3m = bucket_1m // 3
        prev_3m = self.last_bucket_3m
        self.last_bucket_3m, self._new_3m_bar = self._update_ohlc(
            bucket_3m, price, delta_vol, self.ohlc_3m, self.last_bucket_3m)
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
            bucket_5m, price, delta_vol, self.ohlc_5m, self.last_bucket_5m)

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
        if self._debug_cnt < 5:
            log.debug(f"🔍 [3분봉 계산] {self.code} bars길이:{len(bars)}")
            self._debug_cnt += 1
        if len(bars) == 0 and len(self.ohlc_1m) >= 3:
            self._rebuild_3m_from_1m()
            bars = list(self.ohlc_3m)
        if len(bars) >= Config.MA_PERIOD:
            self.ma_3m = sum(b['c'] for b in bars[-Config.MA_PERIOD:]) / Config.MA_PERIOD
        else:
            self.ma_3m = 0.0
        if len(bars) >= Config.MA_LONG_PERIOD:
            self.ma_long_3m = sum(b['c'] for b in bars[-Config.MA_LONG_PERIOD:]) / Config.MA_LONG_PERIOD
        else:
            self.ma_long_3m = 0.0
        if not self._obv_calculated_this_bar:
            if len(bars) >= 2:
                prev_bar = bars[-2]
                cur_bar = bars[-1]
                if cur_bar['c'] > prev_bar['c']:
                    self.obv_3m += cur_bar['v']
                elif cur_bar['c'] < prev_bar['c']:
                    self.obv_3m -= cur_bar['v']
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
            h, l = bars[i]['h'], bars[i]['l']
            ph, pl, pc = bars[i-1]['h'], bars[i-1]['l'], bars[i-1]['c']
            tr = max(h - l, abs(h - pc), abs(l - pc))
            up, dn = h - ph, pl - l
            tr_list.append(tr)
            plus_dm_list.append(up if (up > dn and up > 0) else 0)
            minus_dm_list.append(dn if (dn > up and dn > 0) else 0)
        if len(tr_list) < period: return
        atr = sum(tr_list[-period:]) / period
        if atr == 0: return
        plus_di = (sum(plus_dm_list[-period:]) / period) / atr * 100
        minus_di = (sum(minus_dm_list[-period:]) / period) / atr * 100
        self.dmi_plus_3m = plus_di
        self.dmi_minus_3m = minus_di
        dx = abs(plus_di - minus_di) / (plus_di + minus_di) * 100 if (plus_di + minus_di) > 0 else 0
        self.adx_3m_history.append(dx)
        if len(self.adx_3m_history) >= Config.ADX_PERIOD:
            self.adx_3m = sum(list(self.adx_3m_history)[-Config.ADX_PERIOD:]) / Config.ADX_PERIOD

    def calc_atr(self, period=10):
        bars = list(self.ohlc_1m)
        if len(bars) < period + 1: return 0.0
        try:
            recent = bars[-(period + 1):]
            tr_list = []
            for i in range(1, len(recent)):
                pc = recent[i-1]["c"]
                h, l = recent[i]["h"], recent[i]["l"]
                tr_list.append(max(h - l, abs(h - pc), abs(l - pc)))
            return sum(tr_list) / len(tr_list) if tr_list else 0.0
        except: return 0.0

    def calc_atr_3m(self, period=10):
        bars = list(self.ohlc_3m)
        if len(bars) < period + 1: return 0.0
        recent = bars[-(period + 1):]
        tr_list = []
        for i in range(1, len(recent)):
            pc = recent[i-1]["c"]
            h, l = recent[i]["h"], recent[i]["l"]
            tr_list.append(max(h - l, abs(h - pc), abs(l - pc)))
        return sum(tr_list) / len(tr_list) if tr_list else 0.0

    def get_obv_slope(self):
        hist = list(self.obv_3m_history)
        if len(hist) < 2: return 0.0
        diff = hist[-1] - hist[-2]
        return math.tanh(diff / Config.OBV_SLOPE_SCALE)

    def extract_ai_features(self, current_price: int, open_price: int) -> list:
        power = float(self._last_power) / 100.0
        amt_5s = float(self.amt_5s / 50_000_000.0)
        quote = float(self.ask1_volume / self.bid1_volume) if self.bid1_volume > 0 else 1.0
        op_rate = (((current_price - open_price) / open_price * 100.0) if open_price > 0 else 0.0) / 10.0
        ma_gap = (current_price - self.ma_3m) / self.ma_3m * 100.0 / 10.0 if self.ma_3m > 0 else 0.0
        ma_gap = max(-3.0, min(3.0, ma_gap))
        obv_slope = self.get_obv_slope()
        adx_feat = self.adx_3m / 100.0
        dmi_diff = (self.dmi_plus_3m - self.dmi_minus_3m) / 100.0
        atr_val = self.calc_atr_3m(Config.ATR_PERIOD)
        atr_ratio = (atr_val / current_price * 100.0) / 5.0 if current_price > 0 and atr_val > 0 else 0.0
        atr_ratio = max(0.0, min(3.0, atr_ratio))
        # ★수정(v23.0.13): 합성 부트스트랩 학습 범위(_generate_synthetic_bootstrap_dataset)로 클리핑
        #   (학습 때 보지 못한 값이 들어가 MLP 출력이 포화/왜곡되는 것 방지)
        power = max(0.8, min(2.2, power))
        amt_5s = max(0.1, min(1.6, amt_5s))
        quote = max(0.5, min(3.5, quote))
        op_rate = max(-0.2, min(0.8, op_rate))
        ma_gap = max(-0.3, min(0.3, ma_gap))
        obv_slope = max(-1.0, min(1.0, obv_slope))
        adx_feat = max(0.0, min(0.6, adx_feat))
        dmi_diff = max(-0.4, min(0.4, dmi_diff))
        atr_ratio = max(0.0, min(1.0, atr_ratio))
        return [power, amt_5s, quote, op_rate, ma_gap, obv_slope, adx_feat, dmi_diff, atr_ratio]

    def get_10s_window_data(self, now):
        curr_items = []
        prev_items = []
        for ts, price, power, delta_vol, delta_amt in self._10s_buffer:
            if now - 10 <= ts <= now:
                curr_items.append((price, power, delta_vol, delta_amt))
            elif now - 20 <= ts < now - 10:
                prev_items.append((price, power, delta_vol, delta_amt))
        def calc(items):
            if not items: return None
            start_p = items[0][0]
            end_p = items[-1][0]
            vol = sum(it[2] for it in items)
            amt = sum(it[3] for it in items)
            power_avg = sum(it[1] for it in items) / len(items)
            return {"start_p": start_p, "end_p": end_p, "vol": vol, "amt": amt, "power_avg": power_avg}
        return {"curr": calc(curr_items), "prev": calc(prev_items)}

    def get_5s_avg_amt(self, now):
        total_amt = 0
        count = 0
        for ts, _, amt in self.window_5s:
            if now - 5 <= ts <= now:
                total_amt += amt
                count += 1
        return total_amt / count if count > 0 else 0

    def get_1m_amt(self, now, seconds=60):
        amt_items = list(self.amt_history)
        return sum(a for ts, a in amt_items if ts >= now - seconds)

    def get_1m_amt_prev(self, now, seconds=60):
        amt_items = list(self.amt_history)
        return sum(a for ts, a in amt_items if (now - 2*seconds) <= ts < (now - seconds))

    def is_power_ma_rising_2bars(self):
        h = list(self.power_1m_history)
        if len(h) < 3: return False
        return h[-1] > h[-2] and h[-2] > h[-3]

    def get_recent_3m_bars(self, n=5):
        if len(self.ohlc_3m) < n:
            return None
        return list(self.ohlc_3m)[-n:]

    def get_3m_bar_elapsed(self, now):
        if self.bar_3m_start_ts <= 0:
            return Config.BAR_SECONDS_3M
        elapsed = now - self.bar_3m_start_ts
        if elapsed < 0:
            return Config.BAR_SECONDS_3M
        return min(elapsed, Config.BAR_SECONDS_3M)

    def get_3m_projection_ratio(self, now):
        elapsed = self.get_3m_bar_elapsed(now)
        denom = max(elapsed, Config.MIN_PROJECTION_ELAPSED)
        return Config.BAR_SECONDS_3M / denom

    def is_trading_halted(self):
        now = time.time()
        if now - self._trading_halted_check < 1.0:
            return self._trading_halted_result
        self._trading_halted_check = now
        if self.ask_price == 0 and self.bid_price == 0:
            self._trading_halted_result = True
            return True
        if self.last_close == 0:
            self._trading_halted_result = True
            return True
        if self.ask_price > 0 and self.bid_price > 0:
            spread = (self.ask_price - self.bid_price) / self.bid_price
            if spread > 0.3:
                self._trading_halted_result = True
                return True
        self._trading_halted_result = False
        return False

    def calculate_momentum_score(self) -> float:
        if len(self._momentum_buffer) < Config.MOMENTUM_SHORT_PERIOD + 1:
            return 0.0
        current_price = self._momentum_buffer[-1][1]
        if current_price == 0:
            return 0.0
        short_start_idx = max(0, len(self._momentum_buffer) - Config.MOMENTUM_SHORT_PERIOD - 1)
        short_start_price = self._momentum_buffer[short_start_idx][1]
        short_momentum = (current_price - short_start_price) / short_start_price if short_start_price > 0 else 0
        long_start_idx = max(0, len(self._momentum_buffer) - Config.MOMENTUM_LONG_PERIOD - 1)
        long_start_price = self._momentum_buffer[long_start_idx][1]
        long_momentum = (current_price - long_start_price) / long_start_price if long_start_price > 0 else 0
        normalized_short = min(1.0, max(0.0, short_momentum / 0.02))
        normalized_long = min(1.0, max(0.0, long_momentum / 0.02))
        momentum_score = (normalized_short * 0.5) + (normalized_long * 0.5)
        return momentum_score

    def get_1m_entry_metrics(self, now: float, current_price: int = 0) -> tuple:
        """현재 진행 중인 1분봉의 시가등락률과 시간보정 거래량비율을 계산한다."""
        try:
            if not self.ohlc_1m:
                return None, "1분봉미준비"

            current_bar = self.ohlc_1m[-1]
            open_price = int(current_bar.get("o", 0) or 0)
            if open_price <= 0:
                return None, "1분봉시가오류"

            price = int(current_price if current_price and current_price > 0 else current_bar.get("c", 0) or 0)
            if price <= 0:
                return None, "현재가오류"

            price_rate = (price - open_price) / float(open_price) * 100.0
            now_dt = datetime.fromtimestamp(now)
            today_key = now_dt.strftime("%Y%m%d")
            current_hhmm = now_dt.strftime("%H%M")
            active_bar_date = str(current_bar.get("date", "")).strip()
            active_bar_time = "".join(ch for ch in str(current_bar.get("time", "")) if ch.isdigit())
            if active_bar_date != today_key or len(active_bar_time) < 4 or active_bar_time[:4] != current_hhmm:
                return None, "현재1분봉갱신대기"

            # 현재 진행 중인 봉은 제외하고, 오늘 이미 끝난 1분봉만 기준으로 사용한다.
            completed_volumes = []
            for bar in list(self.ohlc_1m)[:-1]:
                bar_date = str(bar.get("date", "")).strip()
                bar_time = "".join(ch for ch in str(bar.get("time", "")) if ch.isdigit())
                if bar_date != today_key or len(bar_time) < 4:
                    continue
                if bar_time[:4] >= current_hhmm:
                    continue
                volume = int(bar.get("v", 0) or 0)
                if volume > 0:
                    completed_volumes.append(volume)

            lookback_volumes = completed_volumes[-Config.ENTRY_1M_VOLUME_LOOKBACK:]
            if not lookback_volumes:
                return None, "당일완성1분봉거래량기준부족"

            average_volume = sum(lookback_volumes) / float(len(lookback_volumes))
            current_volume = float(current_bar.get("v", 0) or 0)
            if average_volume <= 0 or current_volume <= 0:
                return None, "1분봉거래량미확보"

            # 현재 봉의 경과시간에 맞춰 직전 1분봉 평균 거래량을 비례 보정한다.
            # 첫 몇 초의 과도한 비율 상승을 막기 위해 최소 경과시간을 적용한다.
            elapsed_seconds = float(now) % 60.0
            elapsed_seconds = max(
                Config.ENTRY_1M_VOLUME_MIN_ELAPSED,
                min(60.0, elapsed_seconds)
            )
            expected_volume = average_volume * (elapsed_seconds / 60.0)
            if expected_volume <= 0:
                return None, "예상거래량계산오류"

            volume_ratio = current_volume / expected_volume * 100.0
            return {
                "open_price": open_price,
                "price": price,
                "price_rate": price_rate,
                "current_volume": current_volume,
                "average_volume": average_volume,
                "volume_ratio": volume_ratio,
                "elapsed_seconds": elapsed_seconds,
                "bar_bucket": self.last_bucket_1m,
            }, "OK"
        except Exception as e:
            log.error(f"⚠️ [1분봉진입지표오류] {self.code}: {e}\n{traceback.format_exc()}")
            return None, f"계산오류:{type(e).__name__}"

    def passes_reliable_entry_filter(self, now: float) -> tuple:
        if Config.ENTRY_REQUIRE_MACD:
            if not self.macd_calc.is_ready:
                return False, "MACD미준비"
            if not self.macd_calc.is_rising():
                return False, f"MACD하락(h={self.macd_calc.histogram:.4f},prev={self.macd_calc.prev_histogram:.4f})"

        if Config.ENTRY_REQUIRE_MA20:
            if self.ma_long_3m <= 0:
                return False, "MA20미계산"
            if self.last_close <= self.ma_long_3m:
                return False, f"MA20하회(가:{self.last_close},MA20:{self.ma_long_3m:.1f})"

        if Config.ENTRY_REQUIRE_ADX_MIN > 0:
            if self.adx_3m < Config.ENTRY_REQUIRE_ADX_MIN:
                return False, f"ADX저조({self.adx_3m:.1f}<{Config.ENTRY_REQUIRE_ADX_MIN})"

        if Config.ENTRY_REQUIRE_MA_SEC:
            lt = time.localtime(now)
            is_early = (lt.tm_hour == 9 and lt.tm_min < Config.ENTRY_MA_SEC_BYPASS_UNTIL_MIN)
            if not is_early:
                if self.ma_sec <= 0:
                    return False, f"MA{Config.ENTRY_MA_TF_SEC}s미계산"
                if self.last_close <= self.ma_sec:
                    return False, f"MA{Config.ENTRY_MA_TF_SEC}s하회(가:{self.last_close},MA:{self.ma_sec:.1f})"

        if self.last_quote_ts > 0:
            quote_age = now - self.last_quote_ts
            if quote_age > Config.ENTRY_QUOTE_MAX_AGE:
                return False, f"호가지연({quote_age:.2f}s)"

        if self.last_tick_ts > 0:
            tick_age = now - self.last_tick_ts
            if tick_age > Config.ENTRY_TICK_MAX_AGE:
                return False, f"틱지연({tick_age:.2f}s)"

        return True, "OK"

    def get_buy_amount_min(self, now: float, current_price: int = 0) -> float:
        price = current_price if current_price > 0 else self.last_close
        # ★수정(v23.1.2): 3단계 if/elif → 주가 구간표(get_surge_base_amount) 사용
        base = get_surge_base_amount(price)

        lt = time.localtime(now)
        if lt.tm_hour == 9 and lt.tm_min < Config.SURGE_BUY_EARLY_UNTIL_MIN:
            base = int(base * Config.SURGE_BUY_AMOUNT_MIN_EARLY_MULT)

        if Config.SURGE_BUY_LIQUIDITY_SCALE:
            amt_1m = self.get_1m_amt_prev(now, seconds=60)
            if amt_1m <= 0:
                amt_1m = self.get_1m_amt(now, seconds=60)
            if amt_1m > 0:
                est_buy_1m = amt_1m * 0.5
                scaled = (est_buy_1m / 12.0) * Config.SURGE_LIQUIDITY_K
                scaled = max(Config.SURGE_ABS_FLOOR, scaled)
                lo = base * Config.SURGE_BUY_LIQUIDITY_CAP_LO
                hi = base * Config.SURGE_BUY_LIQUIDITY_CAP_HI
                return max(lo, min(hi, scaled))
        return base

# ============================================================
# 10. DATA MANAGER
# ============================================================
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

# ============================================================
# 11. ORDER MANAGER
# ============================================================
class OrderManager:
    def __init__(self, kiwoom, account):
        self.k = kiwoom
        self.account = account
        self.order_num = 1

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
            [f"ORD_{self.order_num}", screen, self.account, order_type,
             code, qty, price, condition, origin_no]
        )
        direction = "buy" if order_type == 1 else "sell"
        if ret == 0:
            if price == 0:
                log.info(f"📤 주문전송 성공 {code} {qty}주 시장가 ({direction}) (주문번호:{self.order_num})")
            else:
                log.info(f"📤 주문전송 성공 {code} {qty}주 @{price} ({direction}) (주문번호:{self.order_num})")
        else:
            log.error(f"❌ 주문전송 실패 {code} ret={ret} (에러코드:{ret}) 방향:{direction} 수량:{qty} 가격:{price}")
        order_no = self.order_num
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
            [f"CNL_{order_no}", screen, self.account, 4,
             code, qty, 0, "00", str(order_no)]
        )
        if ret == 0:
            log.info(f"🗑️ [주문취소] {code} 주문번호:{order_no} 취소 성공")
        else:
            log.error(f"❌ [주문취소실패] {code} 주문번호:{order_no} ret={ret}")
        return ret

# ============================================================
# 12. SURGE ENTRY DETECTOR
# ============================================================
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
        elapsed = ts - self.first_tick_ts
        if elapsed < self.baseline_seconds:
            return False
        surge_start = ts - self.surge_seconds
        baseline_start = surge_start - self.baseline_seconds
        baseline_tick_count = self._count_range(baseline_start, surge_start)
        return baseline_tick_count >= self.min_baseline_ticks

    def _strength_slope(self, ts: float, lookback_ticks: int = 3) -> float:
        recent = [(t, s) for t, _, s, _ in self.ticks if t >= ts - self.surge_seconds]
        if len(recent) < lookback_ticks:
            return 0.0
        return recent[-1][1] - recent[-lookback_ticks][1]

    def evaluate(self, ts: float, min_surge_value: float, surge_multiple: float,
                 min_buy_ratio: float = 0.6, strength_slope_min: float = 15.0,
                 stock_code: str = "", momentum_score: float = 0.0) -> Dict[str, Any]:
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

        baseline_per_sec = baseline_value / self.baseline_seconds if self.baseline_seconds > 0 else 0
        surge_per_sec = surge_value / self.surge_seconds if self.surge_seconds > 0 else 0

        ratio = (surge_per_sec / baseline_per_sec) if baseline_per_sec > 0 else float('inf')
        buy_ratio = surge_buy_value / surge_total_value if surge_total_value > 0 else 0.5
        avg_trade_value = surge_value / surge_total_count if surge_total_count > 0 else 0
        slope = self._strength_slope(ts)
        baseline_ready = self._has_enough_baseline(ts)

        MIN_TICK_COUNT = 3

        if Config.SURGE_BUY_ONLY_MODE:
            base_surge = (
                surge_buy_value >= min_surge_value and
                surge_buy_count >= Config.SURGE_BUY_TICK_MIN
            )
        else:
            base_surge = (
                baseline_ready and
                surge_value >= min_surge_value and
                ratio >= surge_multiple and
                buy_ratio >= min_buy_ratio and
                surge_total_count >= MIN_TICK_COUNT and
                slope >= strength_slope_min
            )

        # ★수정(v23.1.0): 강한 서지 예외 완화 (2.0배/5틱 → 1.5배/4틱) — 기존 기준은 로그상 통과 불가능 수준
        strong_exception = (
            Config.SURGE_BUY_ONLY_MODE
            and surge_buy_value >= min_surge_value * 1.5
            and surge_buy_count >= 4
        )

        is_surge = base_surge and (
            strong_exception or momentum_score >= Config.MOMENTUM_THRESHOLD
        )

        if not is_surge and stock_code:
            if surge_value >= 500_000 or ratio >= 1.5 or (Config.SURGE_BUY_ONLY_MODE and surge_buy_value >= 500_000):
                if ts - self._last_fail_log_time >= self.fail_log_interval:
                    fail_reasons = []
                    if Config.SURGE_BUY_ONLY_MODE:
                        if surge_buy_value < min_surge_value:
                            fail_reasons.append(f"buy_value={surge_buy_value:,.0f} < {min_surge_value:,.0f}")
                        if surge_buy_count < Config.SURGE_BUY_TICK_MIN:
                            fail_reasons.append(f"buy_count={surge_buy_count} < {Config.SURGE_BUY_TICK_MIN}")
                    else:
                        if not baseline_ready:
                            fail_reasons.append(f"baseline_ready=False (틱수:{surge_total_count})")
                        if surge_value < min_surge_value:
                            fail_reasons.append(f"surge_value={surge_value:,.0f} < {min_surge_value:,.0f}")
                        if ratio < surge_multiple:
                            fail_reasons.append(f"ratio={ratio:.2f} < {surge_multiple:.2f}")
                        if buy_ratio < min_buy_ratio:
                            fail_reasons.append(f"buy_ratio={buy_ratio:.2f} < {min_buy_ratio:.2f}")
                        if slope < strength_slope_min:
                            fail_reasons.append(f"slope={slope:.1f} < {strength_slope_min:.1f}")
                        if surge_total_count < MIN_TICK_COUNT:
                            fail_reasons.append(f"tick_count={surge_total_count} < {MIN_TICK_COUNT}")
                    if not strong_exception and momentum_score < Config.MOMENTUM_THRESHOLD:
                        fail_reasons.append(f"momentum_score={momentum_score:.3f} < {Config.MOMENTUM_THRESHOLD:.2f}")
                    if fail_reasons:
                        log.info(f"🔍 [서지실패-원인] {stock_code} | " + " | ".join(fail_reasons))
                    else:
                        log.warning(f"⚠️ [서지실패-알수없음] {stock_code}")
                    self._last_fail_log_time = ts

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
            "surge_buy_value": surge_buy_value,
            "surge_buy_count": surge_buy_count,
            # ★수정(v23.1.2): 이번 판정에 적용된 서지 매수주도금액 기준값 (로그 표시용)
            "min_surge_value": min_surge_value,
        }

class SurgeEntryDetector:
    def __init__(self,
                 min_surge_value: float = 30_000_000,
                 surge_multiple: float = 3.0,
                 min_buy_ratio: float = 0.75,
                 baseline_seconds: int = 15,
                 surge_seconds: int = 5,
                 min_baseline_ticks: int = 5,
                 strength_slope_min: float = 0.3,
                 force_min_avg_value: float = 5_000_000,
                 force_max_tick_count: int = 8,
                 force_min_buy_ratio: float = 0.7,
                 retail_max_avg_value: float = 1_000_000,
                 retail_min_tick_count: int = 10,
                 retail_min_buy_ratio: float = 0.6):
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
                fail_log_interval=self.fail_log_interval
            )
        return self.windows[stock_code]

    def on_tick(self, stock_code: str, trade_value: float, strength: float,
                is_buy: bool, ts: Optional[float] = None, momentum_score: float = 0.0,
                min_surge_value_override: Optional[float] = None) -> Dict[str, Any]:
        ts = ts if ts is not None else time.time()
        window = self._get_window(stock_code)
        window.add_tick(ts, trade_value, strength, is_buy)
        effective_min_surge = min_surge_value_override if min_surge_value_override is not None else self.min_surge_value
        return window.evaluate(
            ts,
            min_surge_value=effective_min_surge,
            surge_multiple=self.surge_multiple,
            min_buy_ratio=self.min_buy_ratio,
            strength_slope_min=self.strength_slope_min,
            stock_code=stock_code,
            momentum_score=momentum_score,
        )

    def get_signal_type(self, result: Dict[str, Any]) -> str:
        if not result.get("is_surge", False):
            return "일반"
        avg_value = result.get("avg_trade_value", 0)
        tick_count = result.get("tick_count", 0)
        buy_ratio = result.get("buy_ratio", 0.5)
        if (avg_value >= self.force_min_avg_value and
                tick_count <= self.force_max_tick_count and
                buy_ratio >= self.force_min_buy_ratio):
            return "세력"
        elif (avg_value < self.retail_max_avg_value and
                tick_count >= self.retail_min_tick_count and
                buy_ratio >= self.retail_min_buy_ratio):
            return "개인동반"
        else:
            return "일반"

class SurgeEntryIntegration:
    def __init__(self, detector: Optional[SurgeEntryDetector] = None,
                 result_freshness_seconds: Optional[float] = None):
        self.detector = detector or SurgeEntryDetector()
        self._last_result: Dict[str, Dict] = {}
        self._last_result_ts: Dict[str, float] = {}
        self._cooldown: Dict[str, float] = {}
        self._cooldown_seconds = Config.SURGE_COOLDOWN_SECONDS
        self._result_freshness_seconds = (
            result_freshness_seconds if result_freshness_seconds is not None
            else self.detector.surge_seconds
        )
        self._signal_streak: Dict[str, int] = {}
        self._reject_cooldown: Dict[str, float] = {}
        # ★수정(v23.1.0): 동일종목 판단 진행 중 중복 가드 (P2)
        self._dup_guard: Dict[str, float] = {}

    def _get_dynamic_min_surge(self, ts: float, stock=None) -> float:
        lt = time.localtime(ts)
        if lt.tm_hour == 9 and lt.tm_min < Config.SURGE_EARLY_UNTIL_MIN:
            base_min = Config.SURGE_MIN_VALUE_EARLY
        else:
            base_min = Config.SURGE_MIN_VALUE

        if stock is not None and Config.SURGE_DYNAMIC_ENABLED:
            try:
                amt_1m = stock.get_1m_amt(ts, seconds=60)
                if amt_1m > 0:
                    dynamic = (amt_1m / 12.0) * Config.SURGE_LIQUIDITY_K
                    dynamic = max(Config.SURGE_ABS_FLOOR, dynamic)
                    dynamic = min(dynamic, base_min * Config.SURGE_DYNAMIC_MAX_MULT)
                    return dynamic
            except Exception:
                pass
        return base_min

    def on_tick(self, code: str, price: int, volume: int,
                power: float, is_buy: bool, ts: float, stock=None) -> Optional[Dict]:
        clean_code = code[1:] if code.startswith("A") else code
        if clean_code in self._cooldown and ts - self._cooldown[clean_code] < self._cooldown_seconds:
            return None
        trade_value = price * volume

        momentum_score = 0.0
        if stock:
            momentum_score = stock.calculate_momentum_score()

        if Config.SURGE_BUY_ONLY_MODE:
            if stock is not None:
                dynamic_min = stock.get_buy_amount_min(ts, current_price=price)
            else:
                # ★수정(v23.1.2): 3단계 if/elif → 주가 구간표(get_surge_base_amount) 사용
                base = get_surge_base_amount(price)
                lt = time.localtime(ts)
                if lt.tm_hour == 9 and lt.tm_min < Config.SURGE_BUY_EARLY_UNTIL_MIN:
                    base = int(base * Config.SURGE_BUY_AMOUNT_MIN_EARLY_MULT)
                dynamic_min = base
        else:
            dynamic_min = self._get_dynamic_min_surge(ts, stock)

        result = self.detector.on_tick(
            clean_code, trade_value, power, is_buy, ts, momentum_score,
            min_surge_value_override=dynamic_min
        )
        self._last_result[clean_code] = result
        self._last_result_ts[clean_code] = ts

        if result.get("is_surge", False):
            self._signal_streak[clean_code] = self._signal_streak.get(clean_code, 0) + 1
            if self._signal_streak[clean_code] >= Config.ENTRY_CONFIRM_TICKS:
                self._cooldown[clean_code] = ts
                return result
        else:
            self._signal_streak[clean_code] = 0
        return None

    def should_buy(self, code: str, stock, price: float,
                   portfolio: dict, pending_orders: dict,
                   ts: Optional[float] = None) -> bool:
        clean_code = code[1:] if code.startswith("A") else code
        if clean_code in portfolio or clean_code in pending_orders:
            return False
        ts_now = ts if ts is not None else time.time()
        if ts_now - self._reject_cooldown.get(clean_code, 0.0) < 30.0:
            return False
        # ★수정(v23.1.0): 판단 진행 중(P2 가드 시간 내)인 종목은 중복 진입 차단
        if ts_now < self._dup_guard.get(clean_code, 0.0):
            return False
        result = self._last_result.get(clean_code, {})
        if not result.get("is_surge", False):
            return False
        ts = ts if ts is not None else time.time()
        last_ts = self._last_result_ts.get(clean_code)
        if last_ts is None or (ts - last_ts) > self._result_freshness_seconds:
            return False
        if self._signal_streak.get(clean_code, 0) < Config.ENTRY_CONFIRM_TICKS:
            return False
        return True

    # ★수정(v23.1.0): 서지/MLP/Gemini 판단 요청 시 중복 가드 설정 (기존 쿨다운은 max로 유지 — 단축되지 않음)
    def mark_processing(self, code: str, ts: Optional[float] = None):
        clean_code = code[1:] if code.startswith("A") else code
        ts_now = ts if ts is not None else time.time()
        self._dup_guard[clean_code] = max(self._dup_guard.get(clean_code, 0.0), ts_now + Config.SIGNAL_GUARD_SECONDS)

    def mark_rejected(self, code: str, ts: Optional[float] = None):
        clean_code = code[1:] if code.startswith("A") else code
        ts_now = ts if ts is not None else time.time()
        self._reject_cooldown[clean_code] = ts_now

    def get_entry_info(self, code: str, ts: Optional[float] = None) -> Optional[Dict]:
        clean_code = code[1:] if code.startswith("A") else code
        result = self._last_result.get(clean_code, {})
        if not result.get("is_surge", False):
            return None
        ts = ts if ts is not None else time.time()
        last_ts = self._last_result_ts.get(clean_code)
        if last_ts is None or (ts - last_ts) > self._result_freshness_seconds:
            return None
        signal_type = self.detector.get_signal_type(result)
        return {
            "code": clean_code,
            "signal_type": signal_type,
            "surge_ratio": result.get("surge_ratio", 0),
            "surge_value": result.get("surge_value", 0),
            "buy_ratio": result.get("buy_ratio", 0),
            "buy_count": result.get("buy_count", 0),
            "sell_count": result.get("sell_count", 0),
            "tick_count": result.get("tick_count", 0),
            "avg_trade_value": result.get("avg_trade_value", 0),
            "strength_slope": result.get("strength_slope", 0),
            "momentum_score": result.get("momentum_score", 0),
            "signal_streak": self._signal_streak.get(clean_code, 0),
            "surge_buy_value": result.get("surge_buy_value", 0),
            "surge_buy_count": result.get("surge_buy_count", 0),
        }

# ============================================================
# 13. ENGINE
# ============================================================
class Engine:
    def __init__(self, kiwoom, account=None):
        self.k = kiwoom
        self.account = account

        self.surge_detector = SurgeEntryIntegration(
            SurgeEntryDetector(
                min_surge_value=Config.SURGE_MIN_VALUE,
                surge_multiple=Config.SURGE_MULTIPLE,
                min_buy_ratio=Config.SURGE_MIN_BUY_RATIO,
                baseline_seconds=Config.SURGE_BASELINE_SECONDS,
                surge_seconds=Config.SURGE_SECONDS,
                min_baseline_ticks=Config.SURGE_MIN_BASELINE_TICKS,
                strength_slope_min=Config.SURGE_STRENGTH_SLOPE_MIN,
            )
        )

        self.failed_codes = set()
        self._failed_time = {}
        self.portfolio = {}
        self.order_reject_until = {}
        self.order_num = 1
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
            "total_trades": 0, "total_profit_krw": 0,
            "wins": 0, "losses": 0, "pnl": 0.0,
            "win_sum": 0.0, "loss_sum": 0.0,
            "max_profit": -9999.0, "max_loss": 9999.0,
            "raw_wins": 0, "raw_losses": 0, "raw_pnl": 0.0,
            "raw_win_sum": 0.0, "raw_loss_sum": 0.0,
            "raw_max_profit": -9999.0, "raw_max_loss": 9999.0,
        }
        self.prev_close_cache = {}

        self.data = DataManager()
        self.order = OrderManager(kiwoom, account)

        self.pending_orders = {}

        self._last_process = 0
        self._processed_total = 0
        self._last_any_order_time = 0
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

        self._force_sell_done_date = None
        self._force_sell_last_sent = {}
        self._force_sell_fail_count = {}
        self._force_sell_last_order_ts = 0.0
        self._force_sell_start_logged_date = None

        self._screen_counter = 0
        self._last_sync_time = 0

        self._daily_stats_logged = False
        self.realtime_condition_active = False

        self._usb_backup_thread = None
        self._last_usb_backup_req = 0.0
        self._last_usb_backup_time = time.time()

        restore_ai_files_from_usb()

        self.ai_training_data = AITrainingDataStore()
        self.ai_brain = self._load_or_init_ai_brain()
        self.ai_scratch = self._load_or_init_ai_scratch()
        self._last_ai_retrain_time = time.time()
        if len(self.ai_training_data) >= Config.AI_MIN_REAL_SAMPLES:
            self.retrain_ai_with_real_data()

        self._pending_gemini = {}
        self._pending_gemini_feats = {}
        self._pending_gemini_entry = {}
        self._gemini_reject_until = {}
        # ★수정(v23.1.1): 동일 종목 반복 로그 쓰로틀링용 (키: (종류, 종목코드) → 마지막 출력 시각)
        self._log_throttle_ts = {}
        self.gemini_thread = None
        _qwen_key = str(Config.QWEN_API_KEY or "").strip()
        _qwen_ok = bool(
            Config.QWEN_ENABLED and len(_qwen_key) > 20
            and not _qwen_key.endswith("여기에_OpenRouter_키_입력")
            and _qwen_key.startswith(("sk-or-", "gsk_", "sk-"))
        )
        _gemini_key = str(Config.GEMINI_API_KEY or "").strip()
        # ★수정(v23.0.11): "AIzaSy" 접두사 강제 제거 (신형 AQ. 시작 키 허용)
        #   (기존: and _gemini_key.startswith("AIzaSy") and len(_gemini_key) > 20)
        _gemini_ok = bool(
            Config.GEMINI_ENABLED and GEMINI_IMPORT_OK
            and len(_gemini_key) > 20
            and not _gemini_key.startswith("여기에")
        )
        if _qwen_ok or _gemini_ok:
            try:
                self.gemini_thread = GeminiDecisionThread(_gemini_key if _gemini_ok else "")
                self.gemini_thread.decision_ready.connect(self._on_gemini_decision)
                self.gemini_thread.start()
                if _qwen_ok and _gemini_ok:
                    chain_str = "Qwen3 1차 → Gemini 폴백"
                elif _qwen_ok:
                    chain_str = "Qwen3 단독"
                else:
                    chain_str = "Gemini 단독"
                log.info(f"🧠 [AI판단] 판단 스레드 시작 ({chain_str})")
                if NEWS_IMPORT_OK:
                    log.info("📰 [뉴스] 구글 뉴스 RSS 연동됨 (API 키 불필요)")
                else:
                    log.warning("⚠️ [뉴스] 뉴스 수집 모듈 비활성화 (import 실패)")
                if PYKRX_IMPORT_OK and Config.PYKRX_ENABLED:
                    log.info("📊 [섹터] pykrx 섹터 정보 연동됨")
                else:
                    log.warning("⚠️ [섹터] pykrx 비활성화")
            except Exception as e:
                log.error(f"⚠️ [AI판단] 스레드 시작 실패: {e} → AI 판단 비활성화")
                self.gemini_thread = None
        else:
            reasons = []
            if not _qwen_ok:
                reasons.append("Qwen3 API 키 미설정")
            if not _gemini_ok:
                reasons.append("Gemini API 키 미설정/import 실패")
            log.info(f"🧠 [AI판단] 비활성화 ({', '.join(reasons)}) → MLP만으로 매수 판단")

        StateManager.load(self)

        if self.daily_order_date != datetime.now().date():
            previous_date = self.daily_order_date
            previous_blocked = len(self.bought_codes)
            self._reset_daily_order_count()
            self.save()
            log.info(
                f"📅 [전일상태초기화] 저장일:{previous_date} → 오늘 | "
                f"재매수금지 {previous_blocked}개 해제"
            )

        if Config.FORCE_RESET_DAILY_ORDER and self.daily_order_count > 0:
            log.warning(f"⚠️ [강제리셋] daily_order_count를 {self.daily_order_count} → 0 으로 초기화")
            self.daily_order_count = 0
            self.daily_order_date = datetime.now().date()
            self.save()

    # ★수정(v23.1.1): 동일 종목의 반복 로그(서지매수/MLP승인/1분봉 대기)를 ENTRY_LOG_THROTTLE_SECONDS 에 1회로 제한
    #   (틱마다 INFO/DEBUG 로그가 폭주하고, 로그 1줄마다 파일을 열고 닫아 메인 스레드가 느려지는 것을 방지. 매매 로직에는 영향 없음)
    def _throttled_log(self, kind, code, ts, msg, level="info"):
        key = (kind, code)
        last = self._log_throttle_ts.get(key, 0.0)
        if ts - last < Config.ENTRY_LOG_THROTTLE_SECONDS:
            return
        self._log_throttle_ts[key] = ts
        getattr(log, level)(msg)

    def _on_gemini_decision(self, code: str, approved: bool, reason: str):
        req_ts = self._pending_gemini.pop(code, None)
        feats = self._pending_gemini_feats.pop(code, None)
        entry_meta = self._pending_gemini_entry.pop(code, None)

        if req_ts is None:
            return

        if time.time() - req_ts > Config.GEMINI_TIMEOUT_SECONDS:
            log.warning(f"⏰ [Gemini응답지연-폐기] {code} ({time.time()-req_ts:.1f}초)")
            return

        if not approved:
            self._gemini_reject_until[code] = time.time() + Config.GEMINI_REJECT_COOLDOWN_SECONDS
            log.info(f"⛔ [Gemini매수거부] {code} | {reason}")
            return

        if code in self.portfolio or code in self.pending_orders:
            log.info(f"⛔ [Gemini승인-중복차단] {code}")
            return
        if code in self.bought_codes and not Config.ALLOW_REBUY_SAME_DAY:
            return

        stock = self.data.get(code)
        if not stock or stock.last_close <= 0:
            return

        if not self.is_buy_time():
            log.info(f"⏰ [Gemini승인-매수시간종료] {code}")
            return

        log.info(f"✅ [Gemini매수승인] {code} | {reason} → 매수 진행")
        expected_bar_bucket = entry_meta.get("bar_bucket") if isinstance(entry_meta, dict) else None
        # ★수정(v23.1.0): Gemini 승인 응답으로 진입 시 밴드/거래량 재검증 생략 (P3)
        #   (Gemini 응답 지연 8~30초 사이 가격이 밴드를 벗어나 신호가 전량 폐기되는 문제 방지)
        self._buy(
            code, stock.last_close, time.time(), stock,
            feats=feats, expected_bar_bucket=expected_bar_bucket, skip_entry_recheck=True
        )

    def _load_or_init_ai_brain(self):
        model_path = os.path.join(Config.LOG_DIR, Config.AI_MODEL_FILE)
        for path in (model_path, model_path + ".bak"):
            try:
                if os.path.exists(path):
                    with open(path, "rb") as f:
                        model = pickle.load(f)
                    if getattr(model, "input_dim", None) != Config.AI_INPUT_DIM: return train_ai_brain()
                    if path.endswith(".bak"):
                        log.warning("♻️ [AI모델-.bak복구] 본 파일 대신 백업본에서 모델 복구")
                    log.info(f"🧠 [AI모델로드] 모델 로드 완료")
                    return model
            except Exception as e: log.error(f"AI 모델 로드 실패({os.path.basename(path)}): {e}")
        return train_ai_brain()

    def save_ai_brain(self):
        model_path = os.path.join(Config.LOG_DIR, Config.AI_MODEL_FILE)
        try:
            atomic_pickle_dump(self.ai_brain, model_path)
        except Exception as e: log.error(f"AI 모델 저장 실패: {e}")
        self.save_ai_scratch()

    def _ai_scratch_path(self):
        return os.path.join(Config.LOG_DIR, Config.AI_SCRATCH_FILE)

    def save_ai_scratch(self):
        try:
            atomic_pickle_dump(self.ai_scratch, self._ai_scratch_path())
        except Exception as e: log.error(f"AI 스크래치 저장 실패: {e}")

    def _load_or_init_ai_scratch(self):
        scratch_path = self._ai_scratch_path()
        for path in (scratch_path, scratch_path + ".bak"):
            try:
                if os.path.exists(path):
                    with open(path, "rb") as f:
                        scratch = pickle.load(f)
                    if getattr(scratch, "input_dim", None) == Config.AI_INPUT_DIM:
                        log.info("🧠 [AI스크래치로드] 온라인 학습분 복구")
                        return scratch
            except Exception as e: log.error(f"AI 스크래치 로드 실패({os.path.basename(path)}): {e}")
        return self.ai_brain.clone()

    def retrain_ai_with_real_data(self):
        real_samples = list(self.ai_training_data.samples)
        if len(real_samples) < Config.AI_MIN_REAL_SAMPLES: return
        random.shuffle(real_samples)

        val_size = max(5, int(len(real_samples) * 0.2)) if len(real_samples) > 10 else 0
        val_split = real_samples[:val_size] if val_size > 0 else []
        train_split = real_samples[val_size:] if val_size > 0 else real_samples

        candidate = self.ai_scratch.clone()
        candidate.train_batch(train_split, epochs=Config.AI_RETRAIN_EPOCHS, lr=Config.AI_BATCH_LR)

        if val_split:
            old_acc = self.ai_brain.evaluate_accuracy(val_split)
            new_acc = candidate.evaluate_accuracy(val_split)
            if new_acc is not None and (old_acc is None or new_acc + 1e-9 >= old_acc):
                self.ai_brain = candidate
                self.ai_scratch = self.ai_brain.clone()
                self.save_ai_brain()
                old_str = f"{old_acc*100:.1f}%" if old_acc is not None else "0.0%"
                log.info(f"✅ [AI순수학습-반영] 실제 시장데이터 {len(train_split)}건 학습완료 | 검증정확도: {old_str} → {new_acc*100:.1f}%")
                self.backup_to_usb("AI재학습반영")
        else:
            self.ai_brain = candidate
            self.ai_scratch = self.ai_brain.clone()
            self.save_ai_brain()
            log.info(f"✅ [AI순수학습-반영] 실제 시장데이터 {len(train_split)}건 모델 반영 완료")
            self.backup_to_usb("AI재학습반영")

    def _get_next_screen(self):
        self._screen_counter += 1
        return str(2000 + (self._screen_counter % 100))

    def _get_next_tick_price(self, price: int) -> int:
        if price <= 0:
            return 0
        if price < 2000:
            tick = 1
        elif price < 5000:
            tick = 5
        elif price < 20000:
            tick = 10
        elif price < 50000:
            tick = 50
        elif price < 200000:
            tick = 100
        elif price < 500000:
            tick = 500
        else:
            tick = 1000
        if price % tick == 0:
            return price + tick
        else:
            return ((price // tick) + 1) * tick

    def update_account(self, account):
        if account:
            self.account = account
            self.order.account = account
            log.info(f"✅ 계좌 설정: {account}")

    def is_buy_time(self):
        now = time.localtime()
        current = (now.tm_hour, now.tm_min)
        start = (Config.BUY_START_HOUR, Config.BUY_START_MIN)
        end = (Config.BUY_END_HOUR, Config.BUY_END_MIN)
        if not (start <= current < end):
            return False
        if Config.BUY_TIME_FILTER_ENABLED:
            for sh, sm, eh, em in Config.BUY_TIME_RANGES:
                if (sh, sm) <= current < (eh, em):
                    return True
            return False
        return True

    def is_market_open(self):
        now = time.localtime()
        h, m = now.tm_hour, now.tm_min
        if h < 9: return False
        if h > 15: return False
        if h == 15 and m >= 30: return False
        return True

    def is_after_market(self):
        now = time.localtime()
        h, m = now.tm_hour, now.tm_min
        return (h == 15 and m >= 30) or h > 15

    def save(self): StateManager.save(self)

    def backup_to_usb(self, reason="", wait=False):
        if not Config.USB_BACKUP_ENABLED:
            return
        now = time.time()
        if not wait:
            if now - self._last_usb_backup_req < Config.USB_BACKUP_MIN_GAP_SECONDS:
                return
            if self._usb_backup_thread is not None and self._usb_backup_thread.is_alive():
                return
        self._last_usb_backup_req = now
        if wait:
            self._usb_backup_worker(reason)
        else:
            t = threading.Thread(target=self._usb_backup_worker, args=(reason,), daemon=True)
            self._usb_backup_thread = t
            t.start()

    def _usb_backup_worker(self, reason=""):
        try:
            target_drive = find_usb_drive()
            if not target_drive:
                log.warning(f"⚠️ [USB미연결] 사용 가능한 USB 드라이브를 찾지 못해 USB 백업을 건너뜁니다. (사유:{reason})")
                return
            backup_path = os.path.join(target_drive, Config.USB_BACKUP_DIR)
            os.makedirs(backup_path, exist_ok=True)

            today_str = datetime.now().strftime("%Y%m%d")
            src_files = [
                os.path.join(Config.LOG_DIR, Config.AI_MODEL_FILE),
                os.path.join(Config.LOG_DIR, Config.AI_TRAINING_DATA_FILE),
                os.path.join(Config.LOG_DIR, Config.AI_SCRATCH_FILE),
                os.path.join(Config.LOG_DIR, f"daily_summary_{today_str}.txt"),
                Config.STATE_FILE,
            ]
            ok_cnt = 0
            fail_cnt = 0
            for src in src_files:
                if not os.path.exists(src):
                    continue
                dst = os.path.join(backup_path, os.path.basename(src))
                try:
                    with AI_FILE_LOCK:
                        shutil.copy2(src, dst)
                        if os.path.getsize(dst) != os.path.getsize(src):
                            raise IOError("복사 후 파일 크기 불일치")
                    ok_cnt += 1
                except Exception as e:
                    fail_cnt += 1
                    log.error(f"❌ [USB백업-파일실패] {os.path.basename(src)} → {backup_path}: {e}")
            if fail_cnt == 0:
                log.info(f"💾 [USB자동백업완료] {target_drive} ({backup_path}) 폴더로 최신 파일 {ok_cnt}개 복사 성공! (사유:{reason})")
            else:
                log.warning(f"⚠️ [USB백업-일부실패] 성공 {ok_cnt}개 / 실패 {fail_cnt}개 (사유:{reason})")
        except Exception as e:
            log.error(f"❌ USB 자동 백업 중 예외 발생: {e}")

    def _reset_daily_order_count(self):
        today = datetime.now().date()
        if today != self.daily_order_date:
            self.daily_order_count = 0
            self.daily_order_date = today
            self.bought_codes.clear()
            self.stats = {
                "total_trades": 0, "total_profit_krw": 0,
                "wins": 0, "losses": 0, "pnl": 0.0,
                "win_sum": 0.0, "loss_sum": 0.0,
                "max_profit": -9999.0, "max_loss": 9999.0,
                "raw_wins": 0, "raw_losses": 0, "raw_pnl": 0.0,
                "raw_win_sum": 0.0, "raw_loss_sum": 0.0,
                "raw_max_profit": -9999.0, "raw_max_loss": 9999.0,
            }
            self._daily_stats_logged = False
            log.info(f"📊 [통계리셋] 자정 리셋 완료")

    def _check_force_sell(self):
        if not Config.FORCE_SELL_ENABLED:
            return
        today = datetime.now().date()
        if self._force_sell_done_date == today and not self.portfolio:
            return
        now_lt = time.localtime()
        target_reached = (now_lt.tm_hour, now_lt.tm_min) >= (Config.FORCE_SELL_HOUR, Config.FORCE_SELL_MIN)
        if not target_reached:
            return
        if not self.account:
            log.error("❌ [강제청산] 계좌번호 미설정")
            return
        if not self.portfolio:
            log.info(f"⏰ [강제청산] {Config.FORCE_SELL_HOUR:02d}:{Config.FORCE_SELL_MIN:02d} 도달 - 보유 종목 없음")
            self._force_sell_done_date = today
            self.save()
            return

        now = time.time()
        if self._force_sell_start_logged_date != today:
            self._force_sell_start_logged_date = today
            log.warning(f"⏰⏰⏰ [강제청산 시작] 보유종목 {len(self.portfolio)}개 전량 시장가 매도 시도 (15:10 도달)")

        if now - self._force_sell_last_order_ts < Config.FORCE_SELL_ORDER_GAP_SECONDS:
            return

        for code, pos in list(self.portfolio.items()):
            qty = pos.total_qty
            if qty <= 0:
                continue
            stk_fs = self.data.get(code)
            if pos.is_selling and stk_fs and stk_fs.last_close > 0:
                continue
            if now - self._force_sell_last_sent.get(code, 0.0) < Config.FORCE_SELL_RESEND_SECONDS:
                continue

            order_no = self.order.sell(code, qty, 0)
            self._force_sell_last_order_ts = now
            if order_no > 0:
                self._force_sell_last_sent[code] = now
                self._force_sell_fail_count.pop(code, None)
                self.daily_order_count += 1
                pos.is_selling = True
                pos.exit_reason = "15:10강제청산"
                pos.exit_stage = 99
                pos.exit_order_qty = qty
                pos.exit_order_unfilled_qty = qty
                pos.exit_order_no = ""
                pos.exit_cancel_pending = False
                pos.exit_order_sent_time = now
                pos.exit_send_failed = False
                pos.exit_trigger_price = 0
                log.info(f"🔴 [강제청산-매도주문전송] {code} {qty}주 (주문번호:{order_no})")
            else:
                fail_cnt = self._force_sell_fail_count.get(code, 0) + 1
                self._force_sell_fail_count[code] = fail_cnt
                self._force_sell_last_sent[code] = now - Config.FORCE_SELL_RESEND_SECONDS + 1.0
                log.error(f"❌ [강제청산-매도주문실패] {code} ret={order_no} (연속실패 {fail_cnt}회)")
                if fail_cnt >= 3:
                    log.error(f"🚫 [강제청산-최종실패] {code} 연속 {fail_cnt}회 실패, 수동 청산 필요 (자동 재시도는 계속)")
            break

    def _print_daily_stats(self, force=False):
        if self._daily_stats_logged and not force:
            return
        s = self.stats
        total = s.get("total_trades", 0)
        wins = s.get("wins", 0)
        losses = s.get("losses", 0)
        win_rate = (wins / total * 100) if total > 0 else 0
        avg_profit = (s.get("pnl", 0.0) / total) if total > 0 else 0
        avg_win = (s.get("win_sum", 0.0) / wins) if wins > 0 else 0
        avg_loss = (s.get("loss_sum", 0.0) / losses) if losses > 0 else 0
        max_profit = s.get("max_profit", -9999.0)
        max_loss = s.get("max_loss", 9999.0)
        if max_profit == -9999.0: max_profit = 0.0
        if max_loss == 9999.0: max_loss = 0.0

        stats_basis_label = (
            f"📌 [실전 요율 기준 - 수수료 {Config.FEE_RATE*100:.3f}%x2 + 거래세 {Config.TAX_RATE*100:.2f}% 반영]"
        )

        if total == 0:
            log.info("📊 [일일 거래 통계] 오늘 청산된 거래 내역이 없습니다.")
        else:
            log.info("="*60)
            log.info("📊 [일일 거래 최종 통계] (매도 체결 완료 기준)")
            log.info(f"   총 거래 횟수: {total}회")
            log.info(f"   총 실현손익 (원): {s.get('total_profit_krw', 0):+,.0f} 원")
            log.info("-"*60)
            log.info(stats_basis_label)
            log.info(f"   승리: {wins}회, 패배: {losses}회 | 승률: {win_rate:.2f}%")
            log.info(f"   평균 수익률: {avg_profit:+.2f}% | 평균 승리: {avg_win:+.2f}% | 평균 패배: {avg_loss:+.2f}%")
            log.info(f"   최대 수익률: {max_profit:+.2f}% | 최대 손실률: {max_loss:+.2f}%")
            log.info("="*60)

        try:
            summary_lines = []
            summary_lines.append("="*60)
            summary_lines.append(f"📊 [일일 거래 최종 통계] ({datetime.now().strftime('%Y-%m-%d')})")
            if total == 0:
                summary_lines.append("   오늘 청산된 거래 내역이 없습니다. (0건)")
            else:
                summary_lines.append(f"   총 거래 횟수: {total}회")
                summary_lines.append(f"   총 실현손익 (원): {s.get('total_profit_krw', 0):+,.0f} 원")
                summary_lines.append("-"*60)
                summary_lines.append(stats_basis_label)
                summary_lines.append(f"   승리: {wins}회, 패배: {losses}회 | 승률: {win_rate:.2f}%")
                summary_lines.append(f"   평균 수익률: {avg_profit:+.2f}% | 평균 승리: {avg_win:+.2f}% | 평균 패배: {avg_loss:+.2f}%")
                summary_lines.append(f"   최대 수익률: {max_profit:+.2f}% | 최대 손실률: {max_loss:+.2f}%")
            summary_lines.append("="*60)
            summary_text = "\n".join(summary_lines)

            summary_file = os.path.join(Config.LOG_DIR, f"daily_summary_{datetime.now().strftime('%Y%m%d')}.txt")
            with open(summary_file, "w", encoding="utf-8") as f:
                f.write(summary_text)
            log.info(f"📁 통계 요약 파일 저장 완료: {summary_file}")
            self._daily_stats_logged = True
        except Exception as e:
            log.error(f"⚠️ 통계 파일 저장 실패: {e}")
            self._daily_stats_logged = False

    def on_fill_sell(self, code, price, qty):
        pos = self.portfolio.get(code)
        if not pos:
            log.warning(f"⚠️ [매도체결-위치없음] {code}")
            return
        target_qty = pos.total_qty
        pos.sell_entries.append((price, qty))
        pos.sell_filled_qty += qty

        if pos.sell_filled_qty < target_qty:
            remaining = target_qty - pos.sell_filled_qty
            log.warning(
                f"⚠️ [매도체결-부분청산] {code} 보유 {target_qty}주 중 "
                f"누적 {pos.sell_filled_qty}주 체결 (이번체결:{qty}주 @{price}) "
                f"| 잔여 {remaining}주 대기 (통계는 전량 체결 시 일괄 반영)"
            )
            self.save()
            return

        if pos.sell_filled_qty > target_qty:
            log.warning(
                f"⚠️ [매도체결-초과체결] {code} 보유 {target_qty}주인데 누적 {pos.sell_filled_qty}주 체결됨. "
                f"가중평균으로 통계 계산 진행"
            )

        total_sell_qty = pos.sell_filled_qty
        avg_sell_price = (
            sum(p * q for p, q in pos.sell_entries) / total_sell_qty
            if total_sell_qty > 0 else price
        )

        profit_rate = (avg_sell_price - pos.avg_price) / pos.avg_price * 100 if pos.avg_price > 0 else 0
        raw_avg_price = sum(p * q for p, q in pos.entries) / pos.total_qty if pos.total_qty > 0 else pos.avg_price
        raw_profit_rate = (avg_sell_price - raw_avg_price) / raw_avg_price * 100 if raw_avg_price > 0 else 0

        total_buy_amt = sum(p * q for p, q in pos.entries) if pos.entries else (pos.avg_price * total_sell_qty)
        total_sell_amt = sum(p * q for p, q in pos.sell_entries)
        buy_fee = int(total_buy_amt * Config.FEE_RATE)
        sell_fee = int(total_sell_amt * Config.FEE_RATE)
        sell_tax = int(total_sell_amt * Config.TAX_RATE)
        total_cost = buy_fee + sell_fee + sell_tax

        net_profit_krw = (total_sell_amt - total_buy_amt) - total_cost
        net_ret = (net_profit_krw / total_buy_amt * 100.0) if total_buy_amt > 0 else 0.0

        if pos.entry_feats:
            label = 1.0 if net_ret > 0 else 0.0
            self.ai_training_data.add_sample(pos.entry_feats, label)
            self.ai_scratch.train_step(pos.entry_feats, label, lr=Config.AI_ONLINE_LR)
            self.save_ai_scratch()
            log.info(f"🧠 [AI실거래학습완료] {code} 순수익률:{net_ret:+.2f}% -> 라벨:{label}")
            self.backup_to_usb("AI샘플추가")

        s = self.stats
        s["total_trades"] += 1
        s["total_profit_krw"] += net_profit_krw
        s["pnl"] += net_ret
        if net_ret >= 0:
            s["wins"] += 1
            s["win_sum"] += net_ret
            if net_ret > s["max_profit"]: s["max_profit"] = net_ret
        else:
            s["losses"] += 1
            s["loss_sum"] += net_ret
            if net_ret < s["max_loss"]: s["max_loss"] = net_ret

        s["raw_pnl"] += raw_profit_rate
        if raw_profit_rate >= 0:
            s["raw_wins"] += 1
            s["raw_win_sum"] += raw_profit_rate
            if raw_profit_rate > s["raw_max_profit"]: s["raw_max_profit"] = raw_profit_rate
        else:
            s["raw_losses"] += 1
            s["raw_loss_sum"] += raw_profit_rate
            if raw_profit_rate < s["raw_max_loss"]: s["raw_max_loss"] = raw_profit_rate

        del self.portfolio[code]
        self.save()
        fill_count = len(pos.sell_entries)
        log.info(
            f"✅ [매도체결-청산완료] {code} {total_sell_qty}주 (분할체결 {fill_count}건, 가중평균가:{avg_sell_price:,.1f}) "
            f"| 순수익률:{net_ret:+.2f}% ({net_profit_krw:+,.0f}원 | 제비용:{total_cost:,}원) | 모의수익률:{profit_rate:+.2f}%"
        )

    def _can_send_buy_order(self, now):
        if now - self._last_buy_order_time < Config.ORDER_INTERVAL:
            return False
        self._last_buy_order_time = now
        return True

    def _can_send_order(self, is_sell=False):
        self._reset_daily_order_count()
        if self.daily_order_count >= Config.MAX_DAILY_ORDERS:
            log.warning(f"⛔ [주문제한] 일일 최대 주문 횟수({Config.MAX_DAILY_ORDERS}) 도달")
            return False
        return True

    def _can_fire_tr(self):
        now = time.time()
        if now < self._tr_backoff_until:
            return False
        if now - self._last_tr_request_time < Config.TR_REQUEST_INTERVAL:
            return False
        return True

    def _mark_tr_fired(self):
        self._last_tr_request_time = time.time()

    def _tr_failure(self):
        self._tr_failure_count += 1
        if self._tr_failure_count > 10:
            self._tr_backoff_until = time.time() + 5
            self._tr_failure_count = 0
            log.warning("⚠️ TR 요청 과부하 감지, 5초 대기")

    def _tr_success(self):
        self._tr_failure_count = 0

    def sync_portfolio_with_account(self):
        log.info("🔍 [잔고조회] 시작...")
        if not self.account:
            log.error("❌ 계좌번호 미설정")
            return
        try:
            self.k.dynamicCall("SetInputValue(QString, QString)", "계좌번호", self.account)
            self.k.dynamicCall("SetInputValue(QString, QString)", "비밀번호", "")
            self.k.dynamicCall("SetInputValue(QString, QString)", "비밀번호입력매체구분", "00")
            self.k.dynamicCall("SetInputValue(QString, QString)", "조회구분", "2")
            ret = self.k.dynamicCall("CommRqData(QString, QString, int, QString)",
                                     "잔고조회", "opw00018", 0, "2003")
            if ret != 0:
                log.error(f"❌ 잔고조회 요청 실패: ret={ret}")
                return
            log.info("📡 [잔고조회] 요청 전송 완료")
        except Exception as e:
            log.error(f"❌ 잔고조회 요청 예외: {e}\n{traceback.format_exc()}")

    def _auto_sync(self):
        # ★수정(v23.0.11): 계좌번호 미설정(로그인 전)이면 동기화 시도/시각 갱신 없이 대기
        #   (기존: 로그인 전에 _last_sync_time 이 먼저 갱신되어 "❌ 계좌번호 미설정" ERROR 로그 + 이후 300초간 자동동기화 지연)
        if not self.account:
            return
        now = time.time()
        if now - self._last_sync_time < Config.AUTO_SYNC_INTERVAL:
            return
        self._last_sync_time = now
        self.sync_portfolio_with_account()

    def set_conditions(self, codes):
        self._condition_codes = codes
        self._refresh_active()
        for code in codes:
            if code not in self.prev_close_cache:
                if code not in self._prev_close_request_queue and code not in self.failed_codes:
                    self._prev_close_request_queue.append(code)
            if code not in self._init_req_queue and code not in self.failed_codes:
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
        if code not in self.prev_close_cache:
            if code not in self._prev_close_request_queue and code not in self.failed_codes:
                self._prev_close_request_queue.append(code)
        if code not in self._init_req_queue and code not in self.failed_codes:
            self._init_req_queue.append(code)

    def remove_condition(self, code):
        self._condition_codes.discard(code)
        self._exit_grace[code] = time.time()
        log.info(f"⏳ [유예] {code}")

    def _request_init_bars(self, code):
        if self.is_after_market() or self._init_req_requesting or not code or code in self.failed_codes:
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
        log.debug(f"📡 [초기봉요청] {code} (screen:{screen_no})")
        try:
            self.k.dynamicCall("SetInputValue(QString, QString)", "종목코드", code)
            self.k.dynamicCall("SetInputValue(QString, QString)", "틱범위", "1")
            self.k.dynamicCall("SetInputValue(QString, QString)", "수정주가구분", "1")
            self.k.dynamicCall("SetInputValue(QString, QString)", "기준일자", datetime.now().strftime("%Y%m%d"))
            ret = self.k.dynamicCall("CommRqData(QString, QString, int, QString)",
                                   f"초기봉_{code}", "opt10080", 0, screen_no)
            if ret != 0:
                log.debug(f"⚠️ [초기봉요청거부] {code} ret={ret}")
                self._init_req_requesting = False
                self._init_req_requesting_codes.discard(code)
                self._tr_failure()
                self._retry_init_request(code)
        except Exception as e:
            log.error(f"❌ [초기봉요청실패] {code}: {e}")
            self._init_req_requesting = False
            self._init_req_requesting_codes.discard(code)
            self._tr_failure()
            self._retry_init_request(code)

    def _retry_init_request(self, code):
        cnt = self._init_req_retry.get(code, 0) + 1
        self._init_req_retry[code] = cnt
        if cnt > Config.TR_MAX_RETRY:
            log.error(f"🚫 [초기봉포기] {code} {cnt}회 실패")
            self._init_req_retry.pop(code, None)
            self.failed_codes.add(code)
            self._failed_time[code] = time.time()
            self._init_req_requesting_codes.discard(code)
            return
        delay = min(30, 2 ** (cnt - 1))
        self._init_req_queue.append(code)
        log.debug(f"🔄 [초기봉재시도] {code} {cnt}/{Config.TR_MAX_RETRY}")

    def _process_init_queue(self):
        if self.is_after_market():
            return
        if self._init_req_requesting and time.time() - self._init_req_time > Config.TR_REQ_TIMEOUT:
            log.debug(f"⏳ [초기봉요청 타임아웃] 강제 리셋")
            self._init_req_requesting = False
            self._init_req_requesting_codes.clear()
            self._tr_failure()
        if self._init_req_requesting or not self._init_req_queue or not self._can_fire_tr():
            return
        priority_codes = []
        other_codes = []
        for code in self._init_req_queue:
            if code not in self.prev_close_cache:
                priority_codes.append(code)
            else:
                other_codes.append(code)
        self._init_req_queue.clear()
        for code in priority_codes:
            self._init_req_queue.append(code)
        for code in other_codes:
            self._init_req_queue.append(code)
        code = self._init_req_queue.popleft()
        if code in self.failed_codes:
            return
        stock = self.data.get(code)
        if stock._init_done:
            self._init_req_retry.pop(code, None)
            self._tr_success()
            return
        retry_count = self._init_req_retry.get(code, 0)
        if retry_count >= Config.TR_MAX_RETRY:
            log.error(f"🚫 [초기봉포기] {code} {retry_count}회 실패")
            self._init_req_retry.pop(code, None)
            self.failed_codes.add(code)
            self._failed_time[code] = time.time()
            return
        self._request_init_bars(code)

    def _process_prev_close_queue(self):
        if self._prev_close_requesting or not self._prev_close_request_queue or not self._can_fire_tr():
            return
        now = time.time()
        priority_codes = []
        other_codes = []
        for code in self._prev_close_request_queue:
            result = self.surge_detector._last_result.get(code, {})
            last_ts = self.surge_detector._last_result_ts.get(code)
            is_priority = (
                result.get("is_surge", False) and
                last_ts is not None and
                (now - last_ts) <= self.surge_detector._result_freshness_seconds
            )
            if is_priority:
                priority_codes.append(code)
            else:
                other_codes.append(code)
        if priority_codes:
            self._prev_close_request_queue = deque(priority_codes + other_codes)
        while self._prev_close_request_queue:
            code = self._prev_close_request_queue.popleft()
            if code in self.failed_codes or code in self.prev_close_cache:
                continue
            self.request_prev_close(code)
            break

    def _process_open_price_retry_queue(self):
        if not self._open_price_retry_queue:
            return
        if self._prev_close_requesting or not self._can_fire_tr():
            return
        now = time.time()
        if now - self._last_open_price_retry_time < Config.OPEN_PRICE_RETRY_INTERVAL:
            return
        while self._open_price_retry_queue:
            code = self._open_price_retry_queue.popleft()
            if code in self.failed_codes:
                continue
            if code in self.open_price_cache and self.open_price_cache[code] > 0:
                self._open_price_retry_count.pop(code, None)
                continue
            cnt = self._open_price_retry_count.get(code, 0)
            if cnt >= Config.OPEN_PRICE_RETRY_MAX:
                log.warning(f"⚠️ [시가확보포기] {code} {cnt}회 재시도 실패, 전일종가(대체) 기준 계속 사용")
                self._open_price_retry_count.pop(code, None)
                continue
            self._last_open_price_retry_time = now
            log.info(f"🔄 [시가재요청] {code} (시도 {cnt + 1}/{Config.OPEN_PRICE_RETRY_MAX})")
            self.request_prev_close(code, force=True)
            break

    def request_prev_close(self, code, force=False):
        if not force:
            if code in self.prev_close_cache:
                cached_price, cached_time = self.prev_close_cache[code]
                if time.time() - cached_time < Config.PREV_CLOSE_CACHE_TTL:
                    self._prev_close_requesting = False
                    return
        if self._prev_close_requesting or not code or code in self.failed_codes:
            return
        if not self._can_fire_tr():
            if force:
                self._open_price_retry_queue.appendleft(code)
            else:
                self._prev_close_request_queue.appendleft(code)
            return
        self._prev_close_requesting = True
        self._mark_tr_fired()
        screen_no = self._get_next_screen()
        log.debug(f"📡 [전일종가요청] {code} (screen:{screen_no}) force={force}")
        try:
            self.k.dynamicCall("SetInputValue(QString, QString)", "종목코드", code)
            ret = self.k.dynamicCall("CommRqData(QString, QString, int, QString)",
                                   f"전일종가_{code}", "opt10001", 0, screen_no)
            if ret != 0:
                log.debug(f"⚠️ [전일종가요청거부] {code} ret={ret}")
                self._prev_close_requesting = False
                self._tr_failure()
                if force:
                    self._open_price_retry_queue.append(code)
                else:
                    self._retry_prev_close_request(code)
        except Exception as e:
            log.error(f"❌ [전일종가요청실패] {code}: {e}")
            self._prev_close_requesting = False
            self._tr_failure()
            if force:
                self._open_price_retry_queue.append(code)
            else:
                self._retry_prev_close_request(code)

    def _retry_prev_close_request(self, code):
        cnt = self._prev_close_retry.get(code, 0) + 1
        self._prev_close_retry[code] = cnt
        if cnt > Config.TR_MAX_RETRY:
            log.warning(f"⚠️ [전일종가포기] {code} {cnt}회 실패, 대체값 사용")
            self._prev_close_retry.pop(code, None)
            return
        delay = min(30, 3 * cnt)
        self._prev_close_request_queue.append(code)
        log.debug(f"🔄 [전일종가재시도] {code} {cnt}/{Config.TR_MAX_RETRY}")

    def on_receive_tr_data(self, screen, rqname, trcode, record, next):
        if rqname == "잔고조회":
            account_codes = set()
            try:
                cnt = self.k.dynamicCall("GetRepeatCnt(QString, QString)", trcode, rqname)
                log.info(f"📊 [잔고조회] 반복횟수: {cnt}")
                added_count = 0
                for i in range(cnt):
                    code = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                              trcode, rqname, i, "종목번호").strip()
                    if code.startswith("A"): code = code[1:]
                    qty = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                      trcode, rqname, i, "보유수량"))
                    price = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                        trcode, rqname, i, "매입단가"))
                    if price == 0:
                        price = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                            trcode, rqname, i, "매입가"))
                    if qty > 0:
                        account_codes.add(code)
                        if code in self.portfolio:
                            pos = self.portfolio[code]
                            pos.total_qty = qty
                            pos.avg_price = price
                            if not pos.entries or sum(q for _, q in pos.entries) != qty:
                                pos.entries = [(price, qty)]
                            log.info(f"🔄 [잔고동기화-갱신] {code} {qty}주 @{price} (entry_time/is_selling 유지)")
                        else:
                            pos = Position(code)
                            pos.total_qty = qty
                            pos.avg_price = price
                            pos.entries = [(price, qty)]
                            pos.entry_time = time.time()
                            self.portfolio[code] = pos
                            added_count += 1
                            log.info(f"✅ [잔고동기화-추가] {code} {qty}주 @{price}")
                        self.bought_codes.add(code)

                for code in list(self.portfolio.keys()):
                    if code in account_codes:
                        continue
                    pos = self.portfolio[code]
                    if code in self.pending_orders or (time.time() - pos.entry_time) < 60:
                        log.info(f"⏳ [잔고동기화-제거유예] {code} (신규체결/주문대기)")
                        continue
                    log.info(f"🗑️ [잔고동기화-제거] {code} (계좌에 없음)")
                    del self.portfolio[code]

                self._portfolio_synced = True
                self.save()
                log.info(f"✅ [잔고동기화완료] 포트폴리오: {len(self.portfolio)}개 종목 (신규 {added_count}개)")
            except Exception as e:
                log.error(f"⚠️ [잔고조회오류] {e}\n{traceback.format_exc()}")
            return

        if rqname.startswith("전일종가_"):
            code = rqname.replace("전일종가_", "")
            self._prev_close_requesting = False
            try:
                base = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                         trcode, rqname, 0, "기준가").strip()
                cur = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                        trcode, rqname, 0, "현재가").strip()
                close = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                          trcode, rqname, 0, "종가").strip()
                open_raw = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                          trcode, rqname, 0, "시가").strip()
                upper_raw = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                               trcode, rqname, 0, "상한가").strip()
                log.debug(f"[TR확인-opt10001] {code} 기준가='{base}' 현재가='{cur}' 종가='{close}' 시가='{open_raw}' 상한가='{upper_raw}'")
                prev_close = clean_price(base) or clean_price(cur) or clean_price(close)
                if prev_close > 0:
                    self.prev_close_cache[code] = (prev_close, time.time())
                    self._prev_close_retry.pop(code, None)
                    self._tr_success()
                    log.info(f"✅ [전일종가] {code} = {prev_close}")
                else:
                    log.debug(f"⚠️ [전일종가없음] {code}")
                    self._tr_failure()
                    self._retry_prev_close_request(code)

                open_price = clean_price(open_raw)
                if open_price > 0:
                    self.open_price_cache[code] = open_price
                    self._open_price_retry_count.pop(code, None)
                    log.info(f"✅ [당일시가] {code} = {open_price}")
                elif prev_close > 0:
                    cnt = self._open_price_retry_count.get(code, 0) + 1
                    self._open_price_retry_count[code] = cnt
                    if cnt <= Config.OPEN_PRICE_RETRY_MAX:
                        self._open_price_retry_queue.append(code)
                        log.info(f"⚠️ [시가미확보] {code} 시가=0 (기준가/전일종가는 확보됨) → 재시도 큐 등록 ({cnt}/{Config.OPEN_PRICE_RETRY_MAX})")
                    else:
                        log.warning(f"⚠️ [시가확보포기] {code} {cnt}회 실패, 전일종가(대체) 기준으로 계속 진행")
                        self._open_price_retry_count.pop(code, None)

                upper = clean_price(upper_raw)
                if upper > 0:
                    stock = self.data.get(code)
                    if stock:
                        stock.upper_limit = upper
                        log.debug(f"✅ [상한가캐싱] {code} = {upper}")
            except Exception as e:
                log.error(f"⚠️ [전일종가오류] {code}: {e}")
                self._tr_failure()
                self._retry_prev_close_request(code)
            finally:
                self._process_prev_close_queue()
                self._process_open_price_retry_queue()
            return

        if rqname.startswith("초기봉_"):
            code = rqname.replace("초기봉_", "")
            self._init_req_requesting = False
            self._init_req_requesting_codes.discard(code)
            if code in self.failed_codes:
                self._process_init_queue()
                return
            try:
                resp_code_raw = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                   trcode, rqname, 0, "종목코드").strip()
                resp_code = resp_code_raw[1:] if resp_code_raw.startswith("A") else resp_code_raw
                if resp_code and resp_code != code:
                    log.error(f"🚫 [초기봉-종목코드불일치] 요청:{code} 응답:{resp_code}")
                    self._tr_failure()
                    self._retry_init_request(code)
                    return

                cnt = self.k.dynamicCall("GetRepeatCnt(QString, QString)", trcode, rqname)
                log.info(f"📊 [초기봉] {code} 반복횟수: {cnt}")
                if cnt > 0:
                    bars = []
                    for i in range(cnt):
                        try:
                            date = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                      trcode, rqname, i, "일자").strip()
                            time_str = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                          trcode, rqname, i, "시간").strip()
                            ts_full = self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                         trcode, rqname, i, "체결시간").strip()
                            # ★수정(v23.1.1): opt10080 은 '일자'/'시간' 필드가 없고 '체결시간'(YYYYMMDDHHMMSS)만 제공되는 경우
                            #   date/time 이 빈 값이 되어 get_1m_entry_metrics 의 당일 완성 1분봉 필터에서 초기봉이 전부 제외되던 문제
                            #   → 비어 있으면 체결시간에서 보정 (필드가 정상 제공되면 기존 값을 그대로 사용)
                            if not date and len(ts_full) >= 8:
                                date = ts_full[:8]
                            if not time_str and len(ts_full) >= 14:
                                time_str = ts_full[8:14]
                            open_p = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                                 trcode, rqname, i, "시가"))
                            high_p = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                                 trcode, rqname, i, "고가"))
                            low_p = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                                trcode, rqname, i, "저가"))
                            close_p = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                                  trcode, rqname, i, "현재가"))
                            volume = safe_int(self.k.dynamicCall("GetCommData(QString, QString, int, QString)",
                                                                 trcode, rqname, i, "거래량"))
                            if open_p > 0 and high_p > 0 and low_p > 0:
                                if close_p == 0:
                                    close_p = open_p
                                bars.append({
                                    "date": date, "time": time_str, "ts": ts_full,
                                    "open": open_p, "high": high_p,
                                    "low": low_p, "close": close_p,
                                    "volume": volume if volume > 0 else 1,
                                })
                        except Exception as e:
                            log.debug(f"⚠️ [봉파싱오류] {code} index={i}: {e}")
                            continue
                    log.info(f"📊 [초기봉] {code} 유효봉: {len(bars)}/{cnt}")
                    if bars:
                        if all(b.get("ts") for b in bars):
                            bars.sort(key=lambda b: b["ts"])
                        else:
                            bars.reverse()
                            log.debug(f"🔁 [초기봉-순서반전] {code} 체결시간 필드 없음 → 최신순으로 간주하고 반전")
                    if bars:
                        bars = bars[-Config.INIT_BARS_1M:]
                        stock = self.data.get(code)
                        stock.load_initial_bars(bars)

                        # ★수정(v23.0.8): 시가 미확보 문제 수정 - opt10080 초기봉에서 당일 첫 봉의 시가 추출
                        if (code not in self.open_price_cache or self.open_price_cache[code] <= 0) and bars:
                            today_str = datetime.now().strftime("%Y%m%d")
                            for b in bars:
                                if b.get("date") == today_str:
                                    self.open_price_cache[code] = b["open"]
                                    self._open_price_retry_count.pop(code, None)
                                    log.info(f"✅ [시가확보-초기봉추출] {code} = {b['open']} (opt10080)")
                                    break

                        self._init_req_retry.pop(code, None)
                        self._tr_success()
                        log.info(f"✅ [초기봉완료] {code} {len(bars)}개 저장")
                    else:
                        log.debug(f"⚠️ [초기봉없음] {code} 유효봉 0개")
                        self._tr_failure()
                        self._retry_init_request(code)
                else:
                    log.debug(f"⚠️ [초기봉없음] {code} cnt=0")
                    self._tr_failure()
                    self._retry_init_request(code)
            except Exception as e:
                log.error(f"⚠️ [초기봉오류] {code}: {e}")
                self._tr_failure()
                self._retry_init_request(code)
            finally:
                self._process_init_queue()
            return

    def on_tick(self, code, ts, price, delta_vol, power, delta_amt):
        code = code[1:] if code.startswith("A") else code
        stock = self.data.get(code)
        stock.add_tick(ts, price, delta_vol, power, delta_amt)
        stock.add_power(power)
        stock.update_amt_history(ts, delta_amt)
        stock.last_tick_ts = ts
        stock._last_power = power

    def on_quote(self, code, ask, bid):
        code = code[1:] if code.startswith("A") else code
        stock = self.data.get(code)
        stock.ask_price = ask
        stock.bid_price = bid

    def on_chejan(self, gubun, fid_list):
        log.debug(f"📩 [Chejan RAW] gubun={gubun}, fid_list={fid_list}")
        try:
            order_no_str = self.k.dynamicCall("GetChejanData(int)", 9203).strip()
            if not order_no_str:
                return
            try:
                order_no = int(order_no_str)
            except:
                order_no = None
            code = self.k.dynamicCall("GetChejanData(int)", 9001).strip()
            if code.startswith("A"):
                code = code[1:]
            status_raw = self.k.dynamicCall("GetChejanData(int)", 913).strip()
            gubun_maesu_raw = self.k.dynamicCall("GetChejanData(int)", 907).strip()
            is_buy_order = (gubun_maesu_raw == "2")
            is_filled = status_raw in ("2", "3") or "체결" in status_raw
            qty = safe_int(self.k.dynamicCall("GetChejanData(int)", 911))
            price = safe_int(self.k.dynamicCall("GetChejanData(int)", 910))
            unit_qty = safe_int(self.k.dynamicCall("GetChejanData(int)", 915))
            unit_price = safe_int(self.k.dynamicCall("GetChejanData(int)", 914))
            if unit_qty > 0 and unit_price > 0:
                qty = unit_qty
                price = unit_price
            unfilled_qty = safe_int(self.k.dynamicCall("GetChejanData(int)", 902))
            log.debug(f"📩 [체결상세] code:{code} order_no:{order_no} status:{status_raw} qty:{qty} price:{price} 미체결:{unfilled_qty} (단위체결 {unit_qty}@{unit_price})")

            if status_raw in ("1", "3", "접수", "확인"):
                broker_order_no = self.k.dynamicCall("GetChejanData(int)", 9203).strip()
                if broker_order_no and is_buy_order and code in self.pending_orders:
                    self.pending_orders[code]["broker_order_no"] = broker_order_no
                if broker_order_no and (not is_buy_order):
                    pos = self.portfolio.get(code)
                    if pos and pos.is_selling and not pos.exit_order_no:
                        pos.exit_order_no = broker_order_no
                        log.info(f"📌 [매도 원주문번호 확보] {code} 주문번호:{broker_order_no}")
                return

            if is_filled and qty > 0 and price > 0:
                if is_buy_order:
                    self.on_fill_buy(code, price, qty)
                    return
                else:
                    pos = self.portfolio.get(code)
                    if pos and pos.is_selling:
                        if unfilled_qty > 0:
                            pos.exit_order_unfilled_qty = unfilled_qty
                        else:
                            pos.exit_order_unfilled_qty = max(0, pos.exit_order_unfilled_qty - qty)
                    self.on_fill_sell(code, price, qty)
                    pos_after = self.portfolio.get(code)
                    if pos_after and pos_after.is_selling:
                        if pos_after.exit_order_unfilled_qty <= 0:
                            pos_after.is_selling = False
                            pos_after.exit_order_no = ""
                            pos_after.exit_order_qty = 0
                            pos_after.exit_order_unfilled_qty = 0
                            pos_after.exit_cancel_pending = False
                            pos_after.exit_upgrade_target_stage = 0
                            log.info(f"📉 [매도주문 체결완료] {code} 잔여보유:{pos_after.total_qty}주")
                        else:
                            log.info(f"📉 [매도 부분체결 진행중] {code} 체결:{qty}주 | 잔여미체결:{pos_after.exit_order_unfilled_qty}주")
                    return

            if status_raw in ("4", "5", "거부", "취소"):
                log.error(f"🚫 주문 거부/취소 {code} {order_no}")
                self.pending_orders.pop(code, None)
                if not is_buy_order:
                    pos = self.portfolio.get(code)
                    if pos and pos.is_selling and pos.total_qty > 0:
                        pos.exit_order_no = ""
                        pos.exit_cancel_pending = False
                        pos.exit_order_sent_time = time.time()
                        pos.exit_order_unfilled_qty = 0

                        send_qty = pos.exit_order_qty if pos.exit_order_qty > 0 else pos.total_qty
                        send_qty = min(send_qty, pos.total_qty)
                        exit_price = self._get_exit_order_price(code, pos)
                        ret = self.order.sell(code, send_qty, exit_price)
                        if ret > 0:
                            pos.exit_send_failed = False
                            pos.exit_order_qty = send_qty
                            pos.exit_order_unfilled_qty = send_qty
                            log.info(f"🔁 [취소확인 즉시 재전송] {code} {send_qty}주 (시장가:{exit_price==0})")
                        else:
                            pos.exit_send_failed = True
                            pos.exit_last_retry_time = time.time()
                            log.error(f"❌ [재전송 실패] {code} {send_qty}주 결과:{ret}")
        except Exception as e:
            log.error(f"⚠️ 체결오류:\n{traceback.format_exc()}")

    def on_fill_buy(self, code, price, qty):
        pending = self.pending_orders.get(code)
        if pending:
            pending["last_fill_ts"] = time.time()
            filled_qty = pending.get("filled_qty", 0) + qty
            pending["filled_qty"] = filled_qty
            target_qty = pending.get("qty", 0)
            order_no = pending.get("order_no")
            buy_price = pending.get("price", 0)

            if code in self.portfolio:
                pos = self.portfolio[code]
                pos.add_entry(price, qty)
                if pos.entry_feats is None: pos.entry_feats = pending.get("feats")
            else:
                pos = Position(code)
                pos.add_entry(price, qty)
                pos.entry_feats = pending.get("feats")
                self.portfolio[code] = pos

            self.bought_codes.add(code)

            if filled_qty < target_qty:
                remaining_qty = target_qty - filled_qty
                log.info(f"⏳ [부분체결-대기] {code} 목표 {target_qty}주 중 {filled_qty}주 체결됨. 잔여 {remaining_qty}주는 타임아웃({Config.PENDING_TIMEOUT:.0f}초)까지 추가체결 대기")
                self.save()
                return
            else:
                self.pending_orders.pop(code, None)
                self.save()
                signal_price = pending.get("signal_price", 0)
                cur_price = 0
                stock = self.data.get(code)
                if stock and stock.last_close > 0:
                    cur_price = stock.last_close
                ret_pct = ((cur_price - pos.avg_price) / pos.avg_price * 100) if pos.avg_price > 0 else 0
                order_type_str = "시장가" if buy_price == 0 else f"@{buy_price}"
                log.info(
                    f"✅ [매수체결완료(전량)] {code} 목표 {target_qty}주 전량 체결! "
                    f"신호가:{signal_price} 주문가:{order_type_str} 체결가:{price} 현재가:{cur_price} 수익률:{ret_pct:.2f}%"
                )
                return
        else:
            if code in self.portfolio:
                pos = self.portfolio[code]
                pos.add_entry(price, qty)
                pos._update_avg()
                self.save()
                log.info(f"✅ 매수추가체결(수동) {code} {qty}주 @{price}")
            else:
                pos = Position(code)
                pos.add_entry(price, qty)
                self.portfolio[code] = pos
                self.bought_codes.add(code)
                self.save()
                log.info(f"✅ 매수체결완료(수동) {code} {qty}주 @{price}")

    def _get_open_rate(self, code, price):
        open_price = self.open_price_cache.get(code)
        if open_price and open_price > 0:
            rate = (price - open_price) / open_price * 100
            if abs(rate) <= 35.0:
                return rate, "시가"
            log.warning(f"⚠️ [시가이상치폐기] {code} 시가:{open_price} 현재:{price} → {rate:+.1f}% (캐시 무시)")
            try:
                self.open_price_cache.pop(code, None)
            except Exception:
                pass
        prev_close_entry = self.prev_close_cache.get(code)
        if prev_close_entry:
            prev_close_price = prev_close_entry[0]
            if prev_close_price and prev_close_price > 0:
                rate = (price - prev_close_price) / prev_close_price * 100
                if abs(rate) <= 35.0:
                    return rate, "전일종가(대체)"
                log.warning(f"⚠️ [전일종가이상치폐기] {code} 전일:{prev_close_price} 현재:{price} → {rate:+.1f}% (캐시 무시)")
                try:
                    self.prev_close_cache.pop(code, None)
                except Exception:
                    pass
        return None, None

    # ★수정(v23.1.0): skip_entry_recheck 추가 (P3) — Gemini 승인 응답으로 진입 시 밴드/거래량 재검증 생략
    def _buy(self, code, price, ts, stock, feats=None, expected_bar_bucket=None, skip_entry_recheck=False):
        now = time.time()
        code = code.strip()
        if code in self.bought_codes and not Config.ALLOW_REBUY_SAME_DAY:
            return
        if code in self.portfolio or code in self.pending_orders:
            log.warning(f"⛔ [중복매수차단] {code}")
            return
        if not self._can_send_buy_order(now):
            return
        if len(self.portfolio) >= Config.MAX_PORTFOLIO_SIZE:
            log.debug(f"⛔ [보유제한] {code} 최대 {Config.MAX_PORTFOLIO_SIZE}개")
            return
        if not self.order.account:
            log.error(f"❌ 계좌 없음: {code}")
            return
        if not self._can_send_order(is_sell=False):
            log.warning(f"⛔ [주문제한] {code}")
            return

        if not stock:
            log.warning(f"🚫 [1분봉진입필터-차단] {code} 종목 데이터 없음")
            return

        if expected_bar_bucket is not None and stock.last_bucket_1m != expected_bar_bucket:
            log.info(
                f"⏰ [1분봉변경-신호폐기] {code} 신호봉:{expected_bar_bucket} "
                f"현재봉:{stock.last_bucket_1m} → 지연된 매수 차단"
            )
            return

        metric_ts = ts if ts is not None and ts > 0 else now
        entry_metrics, entry_reason = stock.get_1m_entry_metrics(metric_ts, price)
        if not entry_metrics:
            log.info(f"🚫 [1분봉진입필터-차단] {code} 사유:{entry_reason}")
            return

        open_rate_chk = entry_metrics["price_rate"]
        volume_ratio_chk = entry_metrics["volume_ratio"]
        # ★수정(v23.1.0): skip_entry_recheck=True(Gemini 승인 응답) 시에는 밴드/거래량 재검증 생략
        #   (open_rate_chk/volume_ratio_chk 는 아래 로그에서 계속 사용하므로 변수 유지)
        if not skip_entry_recheck:
            if not (Config.ENTRY_1M_PRICE_MIN_PCT <= open_rate_chk <= Config.ENTRY_1M_PRICE_MAX_PCT):
                log.info(
                    f"🚫 [1분봉상승률필터-차단] {code} 현재:{open_rate_chk:+.3f}% "
                    f"허용:{Config.ENTRY_1M_PRICE_MIN_PCT:.1f}~{Config.ENTRY_1M_PRICE_MAX_PCT:.1f}%"
                )
                return
            if volume_ratio_chk < Config.ENTRY_1M_VOLUME_RATIO_MIN:
                log.info(
                    f"🚫 [1분거래량비율필터-차단] {code} 현재:{volume_ratio_chk:.1f}% "
                    f"기준:{Config.ENTRY_1M_VOLUME_RATIO_MIN:.1f}%"
                )
                return

        if stock:
            passed, reason = stock.passes_reliable_entry_filter(now)
            if not passed:
                log.info(f"🚫 [신뢰도필터-차단] {code} 사유:{reason}")
                return

        if stock and stock.last_quote_ts > 0:
            quote_age = time.time() - stock.last_quote_ts
            if quote_age > 2.0:
                log.warning(f"⏳ [호가지연-차단] {code} 호가 데이터 {quote_age:.1f}초 전 → 매수 보류")
                return

        buy_price = price
        if stock and stock.ask1_price > 0 and stock.ask1_price > price:
            next_price = self._get_next_tick_price(stock.ask1_price)
            if stock.upper_limit > 0 and next_price > stock.upper_limit:
                buy_price = stock.upper_limit
                log.warning(f"⚠️ [상한가초과방어] {code} 계산가:{next_price} > 상한가:{stock.upper_limit} → 상한가로 보정")
            else:
                buy_price = next_price
                log.debug(f"📊 [지정가보정] {code} 신호가:{price} → 매도1호가+1틱({stock.ask1_price}→{buy_price})")

        final_entry_rate = (buy_price - entry_metrics["open_price"]) / float(entry_metrics["open_price"]) * 100.0
        # ★수정(v23.1.0): skip_entry_recheck=True(Gemini 승인 응답) 시에는 최종 진입범위 재검증 생략
        if not skip_entry_recheck:
            if not (Config.ENTRY_1M_PRICE_MIN_PCT <= final_entry_rate <= Config.ENTRY_1M_PRICE_MAX_PCT):
                log.info(
                    f"🚫 [지정가보정후진입범위이탈] {code} 주문예정가:{buy_price} "
                    f"1분봉시가:{entry_metrics['open_price']} 등락:{final_entry_rate:+.3f}% "
                    f"허용:{Config.ENTRY_1M_PRICE_MIN_PCT:.1f}~{Config.ENTRY_1M_PRICE_MAX_PCT:.1f}%"
                )
                return

        qty = int(Config.BUY_AMOUNT / buy_price)
        if qty <= 0:
            qty = 1

        if stock and stock.ask1_volume > 0 and qty > stock.ask1_volume * 20:
            log.warning(f"⚠️ [잔량경고] {code} 주문수량:{qty} > 매도1잔량:{stock.ask1_volume} (20배 초과) - 주문은 계속 진행")

        if stock:
            result = self.surge_detector._last_result.get(code, {})
            log.warning(
                f"🔍 [매수직전-신뢰도필터통과] {code} | "
                f"신호가:{price} 현재가:{stock.last_close} | "
                f"매도1:{stock.ask1_price}/{stock.ask1_volume} | "
                f"주문수량:{qty} 주문가:{buy_price} 상한가:{stock.upper_limit} | "
                f"MA{Config.ENTRY_MA_TF_SEC}s:{stock.ma_sec:.1f} | "
                f"1분봉등락:{open_rate_chk:+.3f}% 1분거래량비율:{volume_ratio_chk:.1f}% | "
                f"모멘텀:{result.get('momentum_score', 0):.3f} | "
                f"신호지속:{self.surge_detector._signal_streak.get(code, 0)}틱"
            )

        self.bought_codes.add(code)
        log.info(f"🚫 [재매수금지-선등록] {code}")

        if code in self.pending_orders or code in self.portfolio:
            log.warning(f"⛔ [중복매수차단-최종] {code}")
            self.bought_codes.discard(code)
            return

        self.pending_orders[code] = {
            "price": buy_price,
            "qty": qty,
            "ts": now,
            "stock": stock,
            "signal_price": price,
            "order_no": None,
            "broker_order_no": None,
            "filled_qty": 0,
            "last_fill_ts": 0.0,
            "feats": feats,
        }

        order_no = self.order.buy(code, qty, buy_price)
        if order_no > 0:
            self.pending_orders[code]["order_no"] = order_no
            self.daily_order_count += 1
            log.info(f"📊 [주문카운트] 오늘 {self.daily_order_count}/{Config.MAX_DAILY_ORDERS}회 (매수)")
            log.info(f"📝 주문대기 {code} {qty}주 지정가 @{buy_price} (신호가:{price}) (주문번호:{order_no})")
        else:
            log.error(f"❌ 주문전송 실패 {code} ret={order_no}")
            self.pending_orders.pop(code, None)
            self.bought_codes.discard(code)

    def _get_exit_safe_price(self, code):
        stk = self.data.get(code)
        if stk and stk.bid1_price > 0:
            return stk.bid1_price
        return 0

    def _get_exit_order_price(self, code, pos):
        if pos.exit_stage == 99 or pos.exit_stage == 100:
            return 0
        stk = self.data.get(code)
        if stk and stk.last_close > 0 and pos.exit_trigger_price > 0:
            drop_pct = (pos.exit_trigger_price - stk.last_close) / pos.exit_trigger_price * 100.0
            if drop_pct >= Config.EXIT_FORCE_MARKET_DROP_PCT:
                log.warning(
                    f"🚨 [확실체결-시장가강제전환] {code} 트리거가:{pos.exit_trigger_price:,.0f}원 → "
                    f"현재가:{stk.last_close:,.0f}원 ({drop_pct:.2f}%p 추가하락) → 진짜 시장가로 전환"
                )
                return 0
        return self._get_exit_safe_price(code)

    def _retry_exit_order(self, code, pos, now):
        pos.exit_last_retry_time = now
        send_qty = pos.exit_order_unfilled_qty if pos.exit_order_unfilled_qty > 0 else pos.exit_order_qty
        send_qty = min(send_qty, pos.total_qty)
        if send_qty <= 0:
            send_qty = pos.total_qty

        exit_price = self._get_exit_order_price(code, pos)

        ret = self.order.sell(code, send_qty, exit_price)
        if ret > 0:
            pos.exit_send_failed = False
            pos.exit_order_no = ""
            pos.exit_order_qty = send_qty
            pos.exit_order_unfilled_qty = send_qty
            pos.exit_cancel_pending = False
            pos.exit_order_sent_time = now
            log.info(f"🔁 [매도 재전송 성공] {code} {send_qty}주 (사유:{pos.exit_reason}, 시장가:{exit_price==0})")
        else:
            pos.exit_send_failed = True
            log.error(f"❌ [매도 재전송 실패] {code} 결과:{ret} | 1초 후 재시도")

    def _check_exit(self, code, current_price):
        pos = self.portfolio.get(code)
        if not pos or pos.total_qty <= 0 or current_price <= 0:
            return

        now = time.time()

        if pos.highest_price <= 0 or current_price > pos.highest_price:
            pos.highest_price = current_price

        profit_rate = (current_price - pos.avg_price) / pos.avg_price * 100.0 if pos.avg_price > 0 else 0.0

        if (Config.SLIPPAGE_MARKET_SELL_ENABLED
                and pos.exit_stage != 100
                and profit_rate <= Config.SLIPPAGE_MARKET_SELL_RATE):
            if now - pos.entry_time < Config.SLIPPAGE_ENTRY_GRACE_SECONDS:
                pass
            else:
                pos.exit_stage = 100
                pos.exit_reason = f"슬리피지방지({profit_rate:.2f}%)"

                if pos.is_selling and pos.exit_order_no and not pos.exit_cancel_pending:
                    cancel_qty = pos.exit_order_unfilled_qty if pos.exit_order_unfilled_qty > 0 else pos.exit_order_qty
                    ret = self.order.cancel(code, pos.exit_order_no, cancel_qty)
                    if ret == 0:
                        pos.exit_cancel_pending = True
                        pos.exit_cancel_sent_time = now
                        log.warning(
                            f"🚨 [슬리피지방지-취소후시장가전환] {code} 주문:{pos.exit_order_no} 수량:{cancel_qty} "
                            f"| 손실률:{profit_rate:.2f}%"
                        )
                    else:
                        pos.exit_order_sent_time = now
                        log.error(f"❌ [슬리피지방지-취소실패] {code} 결과:{ret}")
                    return
                elif pos.is_selling:
                    pass
                else:
                    qty = pos.total_qty
                    pos.is_selling = True
                    pos.exit_order_qty = qty
                    pos.exit_order_unfilled_qty = qty
                    pos.exit_order_no = ""
                    pos.exit_cancel_pending = False
                    pos.exit_order_sent_time = now
                    pos.exit_send_failed = False
                    pos.exit_trigger_price = current_price
                    ret = self.order.sell(code, qty, 0)
                    if ret > 0:
                        log.warning(
                            f"🚨🚨 [슬리피지방지-시장가매도] {code} {qty}주 | "
                            f"손실률:{profit_rate:.2f}% | 진입:{pos.avg_price:,.1f} 현재:{current_price:,}"
                        )
                    else:
                        pos.exit_send_failed = True
                        pos.exit_last_retry_time = now
                        log.error(f"❌ [슬리피지방지-매도실패] {code} {qty}주 ret:{ret}")
                    return

        if pos.is_selling:
            if pos.exit_send_failed:
                if now - pos.exit_last_retry_time >= Config.EXIT_RETRY_COOLDOWN_SECONDS:
                    self._retry_exit_order(code, pos, now)
                return

            if not pos.exit_order_no and not pos.exit_cancel_pending:
                elapsed_sent = now - pos.exit_order_sent_time
                if elapsed_sent >= Config.EXIT_ORDER_NO_MAX_WAIT_SECONDS:
                    log.error(f"🚨 [주문번호 미확보 최대타임아웃 초과] {code} 비상 재전송 실행")
                    self._retry_exit_order(code, pos, now)
                elif elapsed_sent >= Config.EXIT_ORDER_NO_WARN_SECONDS:
                    if now - getattr(pos, "_last_order_no_warn_time", 0.0) >= 3.0:
                        pos._last_order_no_warn_time = now
                        log.warning(f"⏱️ [주문번호 미확보 체잔지연] {code} 접수통보 대기 중 ({elapsed_sent:.1f}초 경과) - 잔고 확인")
                        self.sync_portfolio_with_account()
                return

            if pos.exit_order_no and not pos.exit_cancel_pending:
                if now - pos.exit_order_sent_time >= Config.EXIT_MARKET_FILL_WAIT_SECONDS:
                    cancel_qty = pos.exit_order_unfilled_qty if pos.exit_order_unfilled_qty > 0 else pos.exit_order_qty
                    ret = self.order.cancel(code, pos.exit_order_no, cancel_qty)
                    if ret == 0:
                        pos.exit_cancel_pending = True
                        pos.exit_cancel_sent_time = now
                        log.warning(f"↩️ [미체결 취소요청] {code} 주문:{pos.exit_order_no} 수량:{cancel_qty}주 (재전송 예정)")
                    else:
                        pos.exit_order_sent_time = now
                        log.error(f"❌ [취소요청 실패] {code} 결과:{ret}")
                return

            if pos.exit_cancel_pending:
                elapsed_cancel = now - pos.exit_cancel_sent_time
                if elapsed_cancel >= Config.EXIT_CANCEL_FORCE_SELL_SECONDS:
                    log.error(f"🚨 [취소무응답 6초 초과 - 비상 강제청산] {code} 즉시 시장가 전송!")
                    pos.exit_cancel_pending = False
                    pos.exit_order_no = ""
                    self._retry_exit_order(code, pos, now)
                    return
                elif elapsed_cancel >= Config.EXIT_CANCEL_TIMEOUT_SECONDS:
                    cancel_qty = pos.exit_order_unfilled_qty if pos.exit_order_unfilled_qty > 0 else pos.exit_order_qty
                    ret = self.order.cancel(code, pos.exit_order_no, cancel_qty)
                    if ret == 0:
                        pos.exit_cancel_sent_time = now
                        log.warning(f"⏱️ [취소지연 재전송 성공] {code} 주문:{pos.exit_order_no} 수량:{cancel_qty}주 취소 재요청")
                    else:
                        pos.exit_cancel_sent_time = now - Config.EXIT_CANCEL_TIMEOUT_SECONDS + Config.EXIT_RETRY_COOLDOWN_SECONDS
                        log.error(f"❌ [취소지연 재전송 실패] {code} 결과:{ret}")
                return
            return

        sell_qty, sell_reason, stage = 0, "", 0
        elapsed_sec = now - pos.entry_time

        if elapsed_sec >= Config.BREAKOUT_TIMEOUT_SECONDS:
            sell_qty, sell_reason, stage = pos.total_qty, f"6분타임아웃매도 (수익률:{profit_rate:.2f}%)", 4

        if sell_qty > 0:
            pos.is_selling = True
            pos.exit_reason = sell_reason
            pos.exit_stage = stage
            pos.exit_order_qty = sell_qty
            pos.exit_order_unfilled_qty = sell_qty
            pos.exit_order_no = ""
            pos.exit_cancel_pending = False
            pos.exit_upgrade_target_stage = 0
            pos.exit_order_sent_time = now
            pos.exit_send_failed = False
            pos.exit_trigger_price = current_price

            exit_price = self._get_exit_order_price(code, pos)

            ret = self.order.sell(code, sell_qty, exit_price)
            if ret > 0:
                log.info(
                    f"🚨 [매도 전송] {code} {sell_qty}주 (시장가:{exit_price==0}) | 사유:{sell_reason} | 현재가:{current_price:,}원"
                )
            else:
                pos.exit_send_failed = True
                pos.exit_last_retry_time = now
                log.warning(f"⚠️ [매도 전송 실패] {code} {sell_qty}주 결과:{ret} | 1초 후 재시도")

    def process(self):
        now = time.time()

        if now - self._last_ai_retrain_time > Config.AI_RETRAIN_INTERVAL:
            self._last_ai_retrain_time = now
            self.retrain_ai_with_real_data()

        if now - self._last_usb_backup_time > Config.USB_BACKUP_INTERVAL_SECONDS:
            self._last_usb_backup_time = now
            self.backup_to_usb("주기백업")

        if self._pending_gemini:
            expired = [c for c, t in self._pending_gemini.items()
                       if now - t > Config.GEMINI_TIMEOUT_SECONDS]
            for c in expired:
                self._pending_gemini.pop(c, None)
                self._pending_gemini_feats.pop(c, None)
                self._pending_gemini_entry.pop(c, None)
                log.warning(f"⏰ [Gemini타임아웃-응답폐기] {c}")

        now_lt = time.localtime()
        if (now_lt.tm_hour, now_lt.tm_min) >= (Config.STATS_PRINT_HOUR, Config.STATS_PRINT_MIN):
            self._print_daily_stats()
        else:
            self._daily_stats_logged = False

        if self._heartbeat_count % 100 == 0:
            for code in list(self.failed_codes):
                if time.time() - self._failed_time.get(code, 0) > 300:
                    self.failed_codes.remove(code)
                    self._failed_time.pop(code, None)
                    self._init_req_queue.append(code)
                    log.info(f"🔄 [실패복구] {code} 5분 경과, 재요청 시작")

        self._process_init_queue()
        self._process_prev_close_queue()
        self._process_open_price_retry_queue()
        self._auto_sync()
        self._check_force_sell()

        for code, pos in list(self.portfolio.items()):
            stk = self.data.get(code)
            if stk and stk.last_close > 0:
                self._check_exit(code, stk.last_close)

        expired_pending = []
        for code, pending in list(self.pending_orders.items()):
            elapsed = now - pending.get("ts", 0)
            timeout = Config.PENDING_TIMEOUT
            last_fill = pending.get("last_fill_ts", 0)
            if last_fill > 0:
                time_since_last_fill = now - last_fill
                if time_since_last_fill < 5.0:
                    extended_timeout = max(timeout, (last_fill + 5.0) - pending["ts"])
                    timeout = min(extended_timeout, 45.0)
            if elapsed < timeout:
                continue
            filled_qty = pending.get("filled_qty", 0)
            target_qty = pending.get("qty", 0)
            remaining_qty = target_qty - filled_qty
            stock = self.data.get(code)
            if stock:
                remaining_ratio = (remaining_qty / target_qty * 100) if target_qty > 0 else 0
                log.warning(
                    f"⏰ [취소시점] {code} | 현재가:{stock.last_close} | "
                    f"미체결:{remaining_qty}/{target_qty} ({remaining_ratio:.1f}%) | "
                    f"체결:{filled_qty}/{target_qty} | 경과:{elapsed:.1f}초"
                )
            if remaining_qty > 0:
                cancel_no = pending.get("broker_order_no") or pending.get("order_no")
                if cancel_no:
                    self.order.cancel(code, cancel_no, remaining_qty)
            expired_pending.append((code, filled_qty, target_qty))

        for code, filled_qty, target_qty in expired_pending:
            if filled_qty > 0:
                log.warning(f"⏳ [부분체결-타임아웃취소] {code} 목표 {target_qty}주 중 {filled_qty}주만 체결, 잔여 취소")
            else:
                log.warning(f"⏳ [전량미체결-타임아웃취소] {code} → 대기목록 제거")
            self.pending_orders.pop(code, None)

        if self._heartbeat_count % 30 == 0:
            if self._gemini_reject_until:
                for c in [c for c, t in self._gemini_reject_until.items() if now >= t]:
                    self._gemini_reject_until.pop(c, None)
            expired = [c for c, t in self._exit_grace.items() if now - t > Config.EXIT_GRACE_SECONDS]
            for code in expired:
                self._exit_grace.pop(code, None)
                self._condition_codes.discard(code)
                log.info(f"🚫 [유예만료] {code}")
            if expired: self._refresh_active()

        self._heartbeat_count += 1
        if self._heartbeat_count % 20 == 0:
            tick_cnt = sum(len(s.ticks) for s in self.data.stocks.values())
            gemini_pending_str = f"Gemini대기:{len(self._pending_gemini)}" if self.gemini_thread else "Gemini:OFF"
            log.info(f"💓 포트:{len(self.portfolio)} 대기틱:{tick_cnt} "
                     f"종목:{len(self.data.stocks)} 유예:{len(self._exit_grace)} "
                     f"대기주문:{len(self.pending_orders)} "
                     f"초기봉큐:{len(self._init_req_queue)} 전일종가큐:{len(self._prev_close_request_queue)} "
                     f"시가재시도큐:{len(self._open_price_retry_queue)} "
                     f"실패:{len(self.failed_codes)} 재매수금지:{len(self.bought_codes)} "
                     f"주문횟수:{self.daily_order_count}/{Config.MAX_DAILY_ORDERS} "
                     f"{gemini_pending_str}")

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
                while stock.ticks and self._processed_total < Config.MAX_TICKS_PER_LOOP:
                    if time.time() - loop_start > 0.15:
                        return
                    try:
                        ts, price, delta_vol, power, delta_amt = stock.ticks.popleft()
                    except:
                        break
                    if price <= 0:
                        self._processed_total += 1
                        continue
                    stock.last_close = price
                    stock.update_window_5s(ts, price, delta_amt)
                    stock.update_ohlc_sec(ts, price, delta_vol)
                    bucket = self._get_bucket(ts)
                    stock.update_ohlc(bucket, price, delta_vol, ts)

                    if self.portfolio.get(code):
                        self._processed_total += 1
                        continue
                    if code in self.order_reject_until and ts < self.order_reject_until[code]:
                        self._processed_total += 1
                        continue
                    if code in self.bought_codes and not Config.ALLOW_REBUY_SAME_DAY:
                        self._processed_total += 1
                        continue

                    if self.is_buy_time() and self.surge_detector.should_buy(code, stock, price, self.portfolio, self.pending_orders, ts):
                        if self.gemini_thread is not None and time.time() < self._gemini_reject_until.get(code, 0.0):
                            self._processed_total += 1
                            continue
                        entry_info = self.surge_detector.get_entry_info(code, ts)
                        if entry_info:
                            signal_type = entry_info.get("signal_type", "일반")
                            # ★수정(v23.1.1): 동일 종목 반복 로그 쓰로틀링 (매매 로직 영향 없음)
                            self._throttled_log(
                                "서지매수", code, ts,
                                f"🚀 [서지매수-{signal_type}] {code} "
                                f"배율:{entry_info.get('surge_ratio', 0):.1f}x "
                                f"5초대금:{entry_info.get('surge_value', 0):,.0f} "
                                f"매수주도금액:{entry_info.get('surge_buy_value', 0):,.0f} "
                                f"매수비율:{entry_info.get('buy_ratio', 0):.2f} "
                                f"신호지속:{entry_info.get('signal_streak', 0)}틱 "
                                f"모멘텀:{entry_info.get('momentum_score', 0):.3f}"
                            )
                        if code not in self._condition_codes:
                            log.info(f"⛔ [조건이탈-매수제외] {code}")
                            # ★수정(v23.0.12): 같은 서지 결과 반복 평가/로그 폭주 방지 (30초 쿨다운)
                            self.surge_detector.mark_rejected(code, ts)
                            self._processed_total += 1
                            continue
                        entry_metrics, entry_reason = stock.get_1m_entry_metrics(ts, price)
                        if not entry_metrics:
                            # ★수정(v23.1.1): 동일 종목 반복 로그 쓰로틀링
                            self._throttled_log(
                                "지표대기", code, ts,
                                f"⏳ [1분봉진입지표대기] {code} 사유:{entry_reason}",
                                level="debug"
                            )
                            self._processed_total += 1
                            continue

                        open_rate = entry_metrics["price_rate"]
                        volume_ratio_1m = entry_metrics["volume_ratio"]
                        rate_basis = "실시간1분봉시가"
                        open_p = entry_metrics["open_price"]

                        if open_rate < Config.ENTRY_1M_PRICE_MIN_PCT:
                            # +0.3% 도달 전에는 같은 1분봉 안에서 진입 구간에 들어오는지 계속 관찰한다.
                            # ★수정(v23.1.1): 동일 종목 반복 로그 쓰로틀링
                            self._throttled_log(
                                "상승률대기", code, ts,
                                f"⏳ [1분봉상승률대기] {code} 현재:{open_rate:+.3f}% "
                                f"진입하한:{Config.ENTRY_1M_PRICE_MIN_PCT:.1f}%",
                                level="debug"
                            )
                            self._processed_total += 1
                            continue
                        if open_rate > Config.ENTRY_1M_PRICE_MAX_PCT:
                            log.info(
                                f"⛔ [1분봉추격상한-매수제외] {code} 현재:{open_rate:+.3f}% "
                                f"> 상한:{Config.ENTRY_1M_PRICE_MAX_PCT:.1f}%"
                            )
                            self.surge_detector.mark_rejected(code, ts)
                            self._processed_total += 1
                            continue

                        if volume_ratio_1m < Config.ENTRY_1M_VOLUME_RATIO_MIN:
                            # 거래량이 120%에 도달할 수 있도록 현재 신호를 유지하며 재평가한다.
                            # ★수정(v23.1.1): 동일 종목 반복 로그 쓰로틀링
                            self._throttled_log(
                                "거래량대기", code, ts,
                                f"⏳ [1분거래량비율대기] {code} 현재:{volume_ratio_1m:.1f}% "
                                f"기준:{Config.ENTRY_1M_VOLUME_RATIO_MIN:.1f}%",
                                level="debug"
                            )
                            self._processed_total += 1
                            continue

                        feats = stock.extract_ai_features(price, open_p)

                        confidence = self.ai_brain.predict_proba(feats)
                        if confidence < Config.AI_CONFIDENCE_THRESHOLD:
                            log.info(f"⛔ [AI확신도미달-매수제외] {code} AI:{confidence:.1f}% < 기준:{Config.AI_CONFIDENCE_THRESHOLD}%")
                            # ★수정(v23.0.12): 같은 서지 결과로 MLP 재계산/로그 반복 방지 (30초 쿨다운)
                            self.surge_detector.mark_rejected(code, ts)
                            self._processed_total += 1
                            continue
                        # ★수정(v23.1.1): 동일 종목 반복 로그 쓰로틀링
                        self._throttled_log(
                            "MLP승인", code, ts,
                            f"🧠 [MLP승인] {code} 확신도:{confidence:.1f}%"
                        )

                        if self.gemini_thread is not None:
                            if code in self._pending_gemini:
                                self._processed_total += 1
                                continue
                            if len(self._pending_gemini) >= Config.GEMINI_MAX_PENDING:
                                log.warning(f"⏳ [Gemini큐포화] {code} → 기존 MLP만으로 매수 진행")
                                self._buy(code, price, ts, stock, feats=feats, expected_bar_bucket=entry_metrics["bar_bucket"])
                                self._processed_total += 1
                                continue

                            entry_info2 = self.surge_detector.get_entry_info(code, ts) or {}
                            self._pending_gemini[code] = ts
                            self._pending_gemini_feats[code] = feats
                            self._pending_gemini_entry[code] = {
                                "bar_bucket": entry_metrics["bar_bucket"],
                                "open_price": open_p,
                            }
                            self.gemini_thread.request(code, {
                                "price": price,
                                "confidence": confidence,
                                "power": feats[0],
                                "amt_5s": feats[1],
                                "quote": feats[2],
                                "op_rate": feats[3],
                                "ma_gap": feats[4],
                                "obv": feats[5],
                                "adx": feats[6],
                                "dmi": feats[7],
                                "atr": feats[8],
                                "open_rate": open_rate,
                                "rate_basis": rate_basis,
                                "volume_ratio_1m": volume_ratio_1m,
                                "surge_ratio": entry_info2.get("surge_ratio", 0),
                                "surge_value": entry_info2.get("surge_value", 0),
                                "buy_ratio": entry_info2.get("buy_ratio", 0.5),
                                "momentum": entry_info2.get("momentum_score", 0),
                                "signal_streak": entry_info2.get("signal_streak", 0),
                            })
                            # ★수정(v23.1.0): P2 — Gemini 판단 중 동일 서지 신호 재매수 요청 차단 가드 등록
                            self.surge_detector.mark_processing(code, ts)
                            log.info(f"🧠 [MLP승인→Gemini요청] {code} MLP:{confidence:.1f}%")
                        else:
                            self._buy(code, price, ts, stock, feats=feats, expected_bar_bucket=entry_metrics["bar_bucket"])
                    self._processed_total += 1
        except Exception:
            log.error(f"⚠️ Engine crash:\n{traceback.format_exc()}")

    def _refresh_active(self):
        if not self.is_market_open(): return
        exclude_codes = self.bought_codes - set(self.portfolio.keys())
        all_codes = (self._condition_codes | set(self.portfolio.keys()) | set(self._exit_grace.keys())) - exclude_codes
        if not all_codes: return
        code_list = list(all_codes)[:Config.MAX_ACTIVE_STOCKS]
        new_active = set(code_list)
        if new_active == self._active_watch: return
        to_remove = self._active_watch - new_active
        to_add = new_active - self._active_watch
        for code in to_remove:
            if code not in self.portfolio and code not in self._exit_grace:
                self.k.dynamicCall("SetRealRemove(QString, QString)", "1001", code)
        if to_add:
            fids = "10;11;12;13;15;16;27;28;41;42;43;51;228"
            to_add_list = list(to_add)
            for i in range(0, len(to_add_list), Config.REAL_REG_BATCH_SIZE):
                batch = to_add_list[i:i+Config.REAL_REG_BATCH_SIZE]
                real_type = "0" if (not self._active_watch and i == 0) else "1"
                ret = self.k.dynamicCall(
                    "SetRealReg(QString, QString, QString, QString)",
                    "1001", ";".join(batch), fids, real_type
                )
                if ret != 0:
                    for code in batch:
                        self.k.dynamicCall(
                            "SetRealReg(QString, QString, QString, QString)",
                            "1001", code, fids, "1"
                        )
        self._active_watch = new_active
        log.info(f"활성풀: {len(self._active_watch)}개 "
                 f"(조건:{len(self._condition_codes)} 포트:{len(self.portfolio)} 유예:{len(self._exit_grace)} 재매수금지:{len(self.bought_codes)})")

    def _get_bucket(self, ts):
        if self.market_open_epoch is None:
            lt = time.localtime(ts)
            self.market_open_epoch = time.mktime((lt.tm_year, lt.tm_mon, lt.tm_mday, 9, 0, 0, 0, 0, 0))
        elapsed = ts - self.market_open_epoch
        return int(elapsed // 60) if elapsed >= 0 else -1

# ============================================================
# 14. APP
# ============================================================
class App(QMainWindow):
    def __init__(self):
        super().__init__()
        # ★수정(v23.0.11/v23.0.12/v23.0.13/v23.1.0): 창 제목/시작 로그 버전 표기 갱신 (★수정(v23.1.1/v23.1.2): → v23.1.2)
        self.setWindowTitle("NoConditionHunter PRO v23.1.2 + MLP(50%) + Gemini(신형키지원) + 매수금액모드 + 승률개선5종 + 슬리피지-1.5%시장가 + 매매재개4종 + 시가미확보픽스 (SL/TS제거판)")
        self.setGeometry(300, 300, 900, 600)
        log.info("⚡ NoConditionHunter PRO v23.1.2 + MLP(50%) + Gemini(신형키지원) + 승률개선5종 + 슬리피지안전망 + 매매재개4종 + 시가미확보픽스 STARTED")
        log.info(f"📌 1회주문:{Config.BUY_AMOUNT:,}원 | 6분타임아웃:{Config.BREAKOUT_TIMEOUT_SECONDS}초 | 강제청산:{Config.FORCE_SELL_HOUR:02d}:{Config.FORCE_SELL_MIN:02d}")
        log.info(f"📌 서지모드:{'매수금액+유동성' if Config.SURGE_BUY_ONLY_MODE else '거래대금+배율'} | 가격대별기준: {describe_surge_tiers()} | 매수틱≥{Config.SURGE_BUY_TICK_MIN}")
        log.info(f"📌 1분봉진입: +{Config.ENTRY_1M_PRICE_MIN_PCT:.1f}~+{Config.ENTRY_1M_PRICE_MAX_PCT:.1f}% | 1분거래량비율≥{Config.ENTRY_1M_VOLUME_RATIO_MIN:.1f}% | 시간대필터:{'ON' if Config.BUY_TIME_FILTER_ENABLED else 'OFF'} {Config.BUY_TIME_RANGES if Config.BUY_TIME_FILTER_ENABLED else ''}")
        log.info(f"📌 MLP확신도임계:{Config.AI_CONFIDENCE_THRESHOLD}% | Gemini:{'ON' if Config.GEMINI_ENABLED else 'OFF'} | Gemini실패시:{'거부' if Config.GEMINI_FAIL_REJECT else '통과'}")
        log.info(f"📌 슬리피지안전망:{'ON' if Config.SLIPPAGE_MARKET_SELL_ENABLED else 'OFF'} | 진입가대비 {Config.SLIPPAGE_MARKET_SELL_RATE}% 이하 → 즉시 시장가 청산")
        log.info(f"📌 [시가정보] FID16+초기봉 시가캐시 유지(실제 진입판정은 실시간 1분봉 기준) | K=4.0 | CAP_HI=2.0 | 모멘텀=0.03")

        self.k = QAxWidget("KHOPENAPI.KHOpenAPICtrl.1", self)
        self.engine = Engine(self.k, None)

        self.k.OnEventConnect.connect(self._on_login)
        self.k.OnReceiveRealData.connect(self._on_real_data)
        self.k.OnReceiveChejanData.connect(self._on_chejan)
        self.k.OnReceiveConditionVer.connect(self._on_condition_ver)
        self.k.OnReceiveTrCondition.connect(self._on_tr_condition)
        self.k.OnReceiveRealCondition.connect(self._on_real_condition)
        self.k.OnReceiveTrData.connect(self._on_receive_tr_data)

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
        self.timer.start(200)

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
            log.error(f"❌ 로그인 실패: {err}")
            return
        acc_raw = self.k.dynamicCall("GetLoginInfo(QString)", "ACCNO")
        raw_accounts = [x.strip() for x in acc_raw.split(';') if x.strip()]
        if not raw_accounts:
            log.error("❌ 계좌를 찾을 수 없습니다.")
            return
        first_account = raw_accounts[0]
        clean_account = first_account.replace("-", "")
        log.info(f"✅ [선택계좌] '{first_account}' → '{clean_account}'")
        self.engine.update_account(clean_account)
        if self.engine.portfolio:
            log.info(f"📡 [재시작복구] 보유 {len(self.engine.portfolio)}종목 실시간 시세 등록")
            self.engine._refresh_active()
        try:
            self.k.dynamicCall("KOA_Functions(QString, QString)", "ShowAccountWindow", "")
        except Exception as e:
            log.error(f"⚠️ KOA_Functions 호출 실패: {e}")
        self.k.dynamicCall("GetConditionLoad()")
        self.balance_timer.start(2000)

    def _on_receive_tr_data(self, screen, rqname, trcode, record, next):
        self.engine.on_receive_tr_data(screen, rqname, trcode, record, next)

    def _on_condition_ver(self, ret, msg):
        if ret == 1:
            log.info("✅ 조건식 로드 성공")
            self._find_condition()
        else:
            log.error(f"❌ 조건식 로드 실패: {msg}")

    def _find_condition(self):
        data = self.k.dynamicCall("GetConditionNameList()")
        for item in data.split(';'):
            if not item: continue
            parts = item.split('^')
            if len(parts) != 2: continue
            idx, name = parts
            if name.strip() == Config.CONDITION_NAME:
                self.cond_idx = idx
                log.info(f"✅ 조건식 발견: {Config.CONDITION_NAME} (idx:{idx})")
                self._request_condition()
                return
        log.error(f"❌ 조건식 없음: {Config.CONDITION_NAME}")

    def _request_condition(self):
        if not hasattr(self, 'cond_idx'):
            return
        if not self.engine.is_market_open():
            if self.engine.realtime_condition_active:
                try:
                    self.k.dynamicCall("SendConditionStop(QString, QString, int)", "1000", Config.CONDITION_NAME, int(self.cond_idx))
                    log.info("✅ [실시간조건검색해제] 장마감으로 실시간 조건검색 해제")
                except Exception as e:
                    log.debug(f"⚠️ [조건검색해제실패] {e}")
                self.engine.realtime_condition_active = False
            return
        try:
            self.k.dynamicCall("SendConditionStop(QString, QString, int)", "1000", Config.CONDITION_NAME, int(self.cond_idx))
        except Exception as e:
            log.debug(f"⚠️ [조건검색해제실패] {e}")
        self.k.dynamicCall("SendCondition(QString, QString, int, int)", "1000", Config.CONDITION_NAME, int(self.cond_idx), 1)
        self.engine.realtime_condition_active = True

    def _on_tr_condition(self, screen, codes, name, idx, nxt):
        if name != Config.CONDITION_NAME: return
        clean = {c.strip() for c in codes.split(';') if c.strip().isdigit() and len(c.strip()) == 6}
        self.engine.set_conditions(clean)
        log.info(f"🎯 조건식 갱신: {len(clean)}개")

    def _on_real_condition(self, code, event, name, idx):
        if name != Config.CONDITION_NAME: return
        c = code.strip()
        now = time.time()
        key = f"{c}_{event}"
        if now - self._last_condition_event.get(key, 0) < Config.CONDITION_EVENT_DEDUP_SECONDS: return
        self._last_condition_event[key] = now
        if event == "I":
            self.engine.add_condition(c)
            log.info(f"✅ 편입: {c}")
        else:
            self.engine.remove_condition(c)
            log.info(f"❌ 이탈(유예): {c}")

    def _on_real_data(self, code, rtype, data):
        now = time.time()
        if rtype == "주식호가잔량":
            try:
                ask1_price = abs(safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 27)))
                ask1_vol = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 41))
                ask2_vol = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 42))
                ask3_vol = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 43))
                bid1_price = abs(safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 28)))
                bid1_vol = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 51))

                stock = self.engine.data.get(code)
                if stock:
                    stock.ask1_price = ask1_price
                    stock.ask1_volume = ask1_vol
                    stock.ask2_volume = ask2_vol
                    stock.ask3_volume = ask3_vol
                    stock.bid1_price = bid1_price
                    stock.bid1_volume = bid1_vol
                    stock.last_quote_ts = time.time()
                    if ask1_price > 0:
                        self.engine.on_quote(code, ask1_price, bid1_price)
            except Exception as e:
                log.error(f"⚠️ 호가오류 {code}: {e}")
            return

        if rtype != "주식체결": return
        if now - self._last_real_call.get(code, 0) < Config.REAL_DATA_INTERVAL: return
        self._last_real_call[code] = now
        try:
            price_raw = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, Config.FID_PRICE))
            if price_raw == 0: return
            price = abs(price_raw)

            open_price_rt = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, 16))
            if open_price_rt > 0:
                if self.engine.open_price_cache.get(code, 0) != open_price_rt:
                    self.engine.open_price_cache[code] = open_price_rt
                    self.engine._open_price_retry_count.pop(code, None)

            cum_vol = safe_int(self.k.dynamicCall("GetCommRealData(QString, int)", code, Config.FID_CUM_VOL))
            trade_volume_raw = self.k.dynamicCall("GetCommRealData(QString, int)", code, Config.FID_TRADE_VOL)
            trade_volume_str = str(trade_volume_raw).strip() if trade_volume_raw is not None else ""
            trade_volume = safe_int(trade_volume_str)
            power = safe_float(self.k.dynamicCall("GetCommRealData(QString, int)", code, Config.FID_POWER), 100.0)

            stock = self.engine.data.get(code)

            if trade_volume > 0:
                is_buy = not trade_volume_str.startswith("-")
            else:
                if stock and stock.last_close > 0:
                    if price > stock.last_close:
                        is_buy = True
                    elif price < stock.last_close:
                        is_buy = False
                    else:
                        is_buy = (power >= 100.0) if stock is None else getattr(stock, '_last_is_buy', True)
                else:
                    is_buy = (power >= 100.0)

            if stock:
                stock._last_is_buy = is_buy

            if code not in self._last_cum_vol:
                self._last_cum_vol[code] = cum_vol
                delta_vol = 0
            else:
                prev_cum = self._last_cum_vol[code]
                delta_vol = max(0, cum_vol - prev_cum)
            self._last_cum_vol[code] = cum_vol
            delta_amt = delta_vol * price
            if code not in self._data_received:
                self._data_received.add(code)
                log.info(f"📡 [최초수신] {code} 가격:{price} 체결강도:{power:.1f} 매수여부:{is_buy}")

            self.engine.on_tick(code, now, price, delta_vol, power, delta_amt)

            surge_result = self.engine.surge_detector.on_tick(
                code, price, delta_vol, power, is_buy, now, stock
            )
            if surge_result:
                signal_type = self.engine.surge_detector.detector.get_signal_type(surge_result)
                log.info(
                    f"🚀 [서지감지-{signal_type}] {code} "
                    f"배율:{surge_result['surge_ratio']:.1f}x "
                    f"5초대금:{surge_result['surge_value']:,.0f} "
                    f"매수주도금액:{surge_result.get('surge_buy_value', 0):,.0f} "
                    f"(구간:{get_surge_tier_label(price)} 기준:{surge_result.get('min_surge_value', 0):,.0f}) "
                    f"매수비율:{surge_result['buy_ratio']:.2f} "
                    f"신호지속:{self.engine.surge_detector._signal_streak.get(code[1:] if code.startswith('A') else code, 0)}틱 "
                    f"모멘텀:{surge_result.get('momentum_score', 0):.3f}"
                )
        except Exception:
            log.error(f"⚠️ 실시간 오류 {code}:\n{traceback.format_exc()}")

    def _on_chejan(self, gubun, cnt, fid):
        self.engine.on_chejan(gubun, fid)

    def closeEvent(self, event):
        log.info("🛑 [프로그램종료]")
        try:
            self.engine._print_daily_stats(force=True)
        except Exception as e:
            log.error(f"⚠️ 종료 중 통계 저장 실패: {e}")

        try:
            self.engine.save_ai_brain()
            log.info("✅ 종료 전 AI 모델 저장 완료")
        except: pass
        try:
            self.engine.save()
        except: pass
        try:
            self.engine.backup_to_usb("프로그램종료", wait=True)
        except: pass

        try:
            if self.engine.gemini_thread is not None:
                self.engine.gemini_thread.stop()
                self.engine.gemini_thread.wait(3000)
                log.info("✅ [Gemini] 스레드 종료 완료")
        except Exception as e:
            log.error(f"⚠️ [Gemini종료오류] {e}")

        try:
            if hasattr(self, 'cond_idx'):
                self.k.dynamicCall("SendConditionStop(QString, QString, int)", "1000", Config.CONDITION_NAME, int(self.cond_idx))
                log.info("✅ [실시간조건검색해제] 종료 전 등록 해제 완료")
        except Exception as e:
            log.error(f"⚠️ [실시간조건검색해제실패] {e}")
        try:
            self.k.dynamicCall("SetRealRemove(QString, QString)", "1001", "")
        except: pass
        try:
            self.timer.stop()
            self.cond_timer.stop()
            self.save_timer.stop()
            self.balance_timer.stop()
        except: pass
        event.accept()
        QApplication.quit()
        log.info("🛑 프로그램이 완전히 종료되었습니다.")

# ============================================================
# 15. ENTRY
# ============================================================
if __name__ == "__main__":
    app = QApplication(sys.argv)
    w = App()
    w.show()
    sys.exit(app.exec_())
