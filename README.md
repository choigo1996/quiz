# OpenAI 기반 퀴즈 프로그램
# - 주제 후보 5개를 제시하고 사용자가 선택하도록 합니다.
# - 선택된 주제로 10개의 문제/정답/힌트를 생성합니다.
# - 전체 퀴즈에서 힌트는 "힌트!" 입력을 통해 최대 3회 사용 가능합니다.
# - 각 문제는 한 번의 재시도 기회를 제공하며, 틀린 문제는 오답노트에 기록합니다.
from typing import List

from openai import OpenAI
from pydantic import BaseModel

OPENAI_API_KEY = ""

client = OpenAI(api_key=OPENAI_API_KEY)


class SubjectList(BaseModel):
    subjects: List[str]


class QuizItem(BaseModel):
    question: str
    answer: str
    hint: str


class QuizSet(BaseModel):
    items: List[QuizItem]


def fetch_subject_candidates(count: int = 5) -> List[str]:
    prompt = f"""
    아래 요구 사항을 만족하도록 JSON을 생성해주세요.
    - 주제 수는 정확히 {count}개입니다.
    - 주제는 일상생활, 일반 상식, 대중문화, 기초 과학 등 친숙한 분야여야 합니다.
    - 너무 전문적이거나 학술적인 내용(예: 철학 이론, 고대사 세부 사건 등)은 제외합니다.
    - 출력 형식
      {{
        "subjects": ["첫 번째 주제", "두 번째 주제", ...]
      }}
    - 설명이나 불필요한 말은 포함하지 않습니다.
    """

    response = client.responses.parse(
        model="gpt-4o-mini",
        input=prompt,
        text_format=SubjectList,
    )
    return response.output_parsed.subjects[:count]


def choose_subject(subjects: List[str]) -> str:
    print("\n=== 주제 후보 ===")
    for idx, subject in enumerate(subjects, 1):
        print(f"{idx}. {subject}")

    while True:
        choice = input("원하는 주제를 번호 또는 이름으로 입력하세요: ").strip()
        if not choice:
            print("입력이 비어 있습니다. 다시 입력해주세요.")
            continue

        if choice.isdigit():
            index = int(choice)
            if 1 <= index <= len(subjects):
                return subjects[index - 1]
            print("번호가 올바르지 않습니다. 다시 선택해주세요.")
            continue

        normalized_choice = choice.casefold()
        for subject in subjects:
            if subject.casefold() == normalized_choice:
                return subject
        print("목록에 없는 주제입니다. 다시 입력해주세요.")


def generate_quiz_items(subject: str, count: int = 10) -> List[QuizItem]:
    prompt = f"""
    아래 요구 사항을 만족하도록 JSON을 생성해주세요.
    - 주제: {subject}
    - 총 {count}개의 문제를 만듭니다.
    - 각 항목은 question(문제), answer(정답), hint(힌트) 필드를 갖습니다.
    - 모든 내용은 한국어로 작성합니다.
    - 출력 형식
      {{
        "items": [
          {{"question": "문제 내용", "answer": "정답", "hint": "힌트"}},
          ...
        ]
      }}
    - 설명이나 불필요한 문장은 포함하지 않습니다.
    """

    response = client.responses.parse(
        model="gpt-4o-mini",
        input=prompt,
        text_format=QuizSet,
    )
    items = response.output_parsed.items
    if len(items) < count:
        raise ValueError("생성된 문제 수가 부족합니다.")
    return items[:count]


def run_quiz(quiz_items: List[QuizItem], hint_limit: int = 3) -> None:
    score = 0
    hints_left = hint_limit
    wrong_notes = []

    print("\n=== 퀴즈를 시작합니다! ===")
    print("힌트를 사용하려면 '힌트!'라고 입력하세요.")
    print(f"전체 퀴즈에서 힌트는 총 {hint_limit}회까지 사용할 수 있습니다.\n")

    for index, item in enumerate(quiz_items, 1):
        attempts = 0
        first_wrong_answer = None

        print(f"\n문제 {index}. {item.question}")
        while True:
            if hints_left > 0:
                print(f"(힌트 남은 횟수: {hints_left})")
            else:
                print("(힌트 사용 불가)")

            user_input = input("당신의 답: ").strip()
            if not user_input:
                print("입력이 비어 있습니다. 다시 입력해주세요.")
                continue

            if user_input.casefold() == "힌트!".casefold():
                if hints_left > 0:
                    print(f"힌트: {item.hint}")
                    hints_left -= 1
                else:
                    print("더 이상 힌트를 사용할 수 없습니다.")
                continue

            attempts += 1
            normalized_answer = item.answer.strip()
            if user_input.strip().casefold() == normalized_answer.casefold():
                print("정답입니다!")
                score += 1
                break

            if attempts == 1:
                first_wrong_answer = user_input
                print("틀렸습니다. 재시도 기회는 한 번뿐입니다.")
                continue

            wrong_notes.append(
                {
                    "question": item.question,
                    "answer": normalized_answer,
                    "attempts": [first_wrong_answer, user_input],
                }
            )
            print(f"틀렸습니다. 정답은 '{normalized_answer}' 입니다.")
            break

    print("\n=== 결과 ===")
    print(f"점수: {score} / {len(quiz_items)}")

    if wrong_notes:
        print("\n--- 오답 노트 ---")
        for note in wrong_notes:
            print(f"문제: {note['question']}")
            print(f"정답: {note['answer']}")
            first_try, second_try = note["attempts"]
            print(f"첫 번째 답: {first_try}")
            print(f"두 번째 답: {second_try}")
            print("-" * 20)
    else:
        print("\n모든 문제를 맞혔습니다! 오답 노트가 없습니다.")


def play_quiz() -> None:
    while True:
        subjects = fetch_subject_candidates()
        selected_subject = choose_subject(subjects)
        quiz_items = generate_quiz_items(selected_subject)
        run_quiz(quiz_items)

        retry = input("\n다시 도전할까요? (y/n): ").strip().lower()
        if retry not in {"y", "yes"}:
            print("퀴즈를 종료합니다. 수고하셨습니다!")
            break


if __name__ == "__main__":
    play_quiz()
