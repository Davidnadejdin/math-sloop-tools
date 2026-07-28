<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const MIN_SIZE = 1
const MAX_ROWS = 8
const MAX_COLS = 10

const subscriptDigits = ['₀', '₁', '₂', '₃', '₄', '₅', '₆', '₇', '₈', '₉']
const toSubscript = (number) => String(number).split('').map((digit) => subscriptDigits[Number(digit)]).join('')
const rowName = (index) => `R${toSubscript(index + 1)}`

function bigintAbs(value) {
  return value < 0n ? -value : value
}

function gcd(a, b) {
  a = bigintAbs(a)
  b = bigintAbs(b)

  while (b !== 0n) [a, b] = [b, a % b]
  return a || 1n
}

class Fraction {
  constructor(numerator, denominator = 1n) {
    if (denominator === 0n) throw new Error('Знаменатель не может быть равен нулю.')

    if (denominator < 0n) {
      numerator = -numerator
      denominator = -denominator
    }

    const divisor = gcd(numerator, denominator)
    this.n = numerator / divisor
    this.d = denominator / divisor
  }

  static zero() { return new Fraction(0n) }
  static one() { return new Fraction(1n) }

  static parse(rawValue) {
    const value = String(rawValue).trim().replace(',', '.')
    if (value === '') return Fraction.zero()

    const fractionMatch = value.match(/^([+-]?\d+)\s*\/\s*([+-]?\d+)$/)
    if (fractionMatch) return new Fraction(BigInt(fractionMatch[1]), BigInt(fractionMatch[2]))

    if (/^[+-]?\d+$/.test(value)) return new Fraction(BigInt(value))

    const decimalMatch = value.match(/^([+-]?)(?:(\d+)(?:\.(\d*))?|\.(\d+))$/)
    if (decimalMatch) {
      const sign = decimalMatch[1] === '-' ? -1n : 1n
      const whole = decimalMatch[2] || '0'
      const decimals = decimalMatch[3] !== undefined ? decimalMatch[3] : decimalMatch[4]
      const denominator = 10n ** BigInt(decimals.length)
      const numerator = BigInt(whole) * denominator + BigInt(decimals || '0')
      return new Fraction(sign * numerator, denominator)
    }

    throw new Error(`Некорректное число: «${rawValue}».`)
  }

  add(other) { return new Fraction(this.n * other.d + other.n * this.d, this.d * other.d) }
  sub(other) { return new Fraction(this.n * other.d - other.n * this.d, this.d * other.d) }
  mul(other) { return new Fraction(this.n * other.n, this.d * other.d) }
  div(other) {
    if (other.isZero()) throw new Error('Деление на ноль.')
    return new Fraction(this.n * other.d, this.d * other.n)
  }
  neg() { return new Fraction(-this.n, this.d) }
  isZero() { return this.n === 0n }
  isOne() { return this.n === this.d }
  equals(other) { return this.n === other.n && this.d === other.d }
  toString() { return this.d === 1n ? this.n.toString() : `${this.n}/${this.d}` }
}

const cloneMatrix = (source) => source.map((row) => row.slice())
const zeroMatrix = (rowCount, colCount) => Array.from(
  { length: rowCount },
  () => Array.from({ length: colCount }, () => Fraction.zero()),
)
const exampleMatrix = () => [
  [new Fraction(-1n), new Fraction(2n), new Fraction(-1n)],
  [new Fraction(2n), new Fraction(3n), new Fraction(1n)],
  [new Fraction(0n), new Fraction(1n), new Fraction(3n)],
]

const rows = ref(3)
const cols = ref(3)
const augmented = ref(false)
const matrix = ref(exampleMatrix())
const matrixInputs = ref([])
const invalidCells = ref(new Set())
const history = ref([])
const historyIndex = ref(-1)
const activeTab = ref('add')
const toast = ref({ message: '', type: 'normal', visible: false })

const addTarget = ref(1)
const addSource = ref(0)
const addFactor = ref('2')
const swapFirst = ref(0)
const swapSecond = ref(1)
const scaleRow = ref(0)
const scaleFactor = ref('2')
const rectanglePivotRow = ref(0)
const rectanglePivotCol = ref(0)
const rectangleTargetRow = ref(1)
const rectangleTargetCol = ref(1)
const gaussResult = ref('')
const matrixPinned = ref(true)

let toastTimeout

const rowOptions = computed(() => Array.from({ length: rows.value }, (_, index) => ({
  value: index,
  label: rowName(index),
})))

const addFormula = computed(() => {
  const factor = safeFactorString(addFactor.value)
  const sign = factor.startsWith('-') ? '−' : '+'
  const absoluteFactor = factor.startsWith('-') ? factor.slice(1) : factor
  return `${rowName(addTarget.value)} ← ${rowName(addTarget.value)} ${sign} ${formatCoefficient(absoluteFactor)}${rowName(addSource.value)}`
})

const swapFormula = computed(() => `${rowName(swapFirst.value)} ↔ ${rowName(swapSecond.value)}`)
const scaleFormula = computed(() => `${rowName(scaleRow.value)} ← ${formatCoefficient(safeFactorString(scaleFactor.value))}${rowName(scaleRow.value)}`)

const rectangleRule = computed(() => {
  const pivot = matrix.value[rectanglePivotRow.value]?.[rectanglePivotCol.value]
  const target = matrix.value[rectangleTargetRow.value]?.[rectangleTargetCol.value]
  const rowValue = matrix.value[rectangleTargetRow.value]?.[rectanglePivotCol.value]
  const columnValue = matrix.value[rectanglePivotRow.value]?.[rectangleTargetCol.value]

  if (!pivot || !target || !rowValue || !columnValue || pivot.isZero()) return null

  return {
    pivot,
    target,
    rowValue,
    columnValue,
    result: target.sub(rowValue.mul(columnValue).div(pivot)),
  }
})

const metrics = computed(() => {
  try {
    const current = matrix.value
    const rank = rankOf(current)
    const coefficientMatrix = augmented.value && cols.value > 1
      ? current.map((row) => row.slice(0, -1))
      : current
    const determinant = determinantOf(coefficientMatrix)

    if (!augmented.value || cols.value < 2) {
      return {
        rank: { value: String(rank), className: '' },
        determinant: {
          value: determinant === null ? 'не определён' : determinant.toString().replace('-', '−'),
          className: determinant && !determinant.isZero() ? 'good' : determinant ? 'warn' : '',
        },
        system: { value: '—', className: '' },
      }
    }

    const rankA = rankOf(coefficientMatrix)
    const system = rankA < rank
      ? { value: 'нет решений', className: 'bad' }
      : rankA === cols.value - 1
        ? { value: 'одно решение', className: 'good' }
        : { value: '∞ решений', className: 'warn' }

    return {
      rank: { value: String(rank), className: '' },
      determinant: {
        value: determinant === null ? 'не определён' : determinant.toString().replace('-', '−'),
        className: determinant && !determinant.isZero() ? 'good' : determinant ? 'warn' : '',
      },
      system,
    }
  } catch {
    return {
      rank: { value: '—', className: '' },
      determinant: { value: '—', className: '' },
      system: { value: '—', className: '' },
    }
  }
})

const historyEntries = computed(() => history.value.slice(1).map((entry, index) => ({
  ...entry,
  index: index + 1,
})))

function showToast(message, type = 'normal') {
  clearTimeout(toastTimeout)
  toast.value = { message, type, visible: true }
  toastTimeout = setTimeout(() => {
    toast.value.visible = false
  }, 2600)
}

function syncMatrixInputs() {
  matrixInputs.value = matrix.value.map((row) => row.map((cell) => cell.toString()))
  invalidCells.value = new Set()
}

function isInvalid(row, col) {
  return invalidCells.value.has(`${row}-${col}`)
}

function matrixCellClass(row, col) {
  return {
    invalid: isInvalid(row, col),
    augmented: augmented.value && col === cols.value - 1 && cols.value > 1,
    'rule-pivot-cell': row === rectanglePivotRow.value && col === rectanglePivotCol.value,
    'rule-target-cell': row === rectangleTargetRow.value && col === rectangleTargetCol.value,
    'rule-helper-cell': (row === rectangleTargetRow.value && col === rectanglePivotCol.value)
      || (row === rectanglePivotRow.value && col === rectangleTargetCol.value),
  }
}

function setCellValidity(row, col, valid) {
  const key = `${row}-${col}`
  const next = new Set(invalidCells.value)
  if (valid) next.delete(key)
  else next.add(key)
  invalidCells.value = next
}

function onMatrixInput(row, col) {
  try {
    matrix.value[row][col] = Fraction.parse(matrixInputs.value[row][col])
    setCellValidity(row, col, true)
    gaussResult.value = ''
  } catch {
    setCellValidity(row, col, false)
  }
}

function normalizeCell(row, col) {
  try {
    const value = Fraction.parse(matrixInputs.value[row][col])
    matrix.value[row][col] = value
    matrixInputs.value[row][col] = value.toString()
    setCellValidity(row, col, true)
    gaussResult.value = ''
  } catch {
    setCellValidity(row, col, false)
  }
}

function readMatrixInputs({ normalize = false } = {}) {
  const next = zeroMatrix(rows.value, cols.value)
  let valid = true

  matrixInputs.value.forEach((row, rowIndex) => {
    row.forEach((input, colIndex) => {
      try {
        const value = Fraction.parse(input)
        next[rowIndex][colIndex] = value
        if (normalize) matrixInputs.value[rowIndex][colIndex] = value.toString()
        setCellValidity(rowIndex, colIndex, true)
      } catch {
        valid = false
        setCellValidity(rowIndex, colIndex, false)
      }
    })
  })

  if (!valid) throw new Error('Исправьте выделенные значения в матрице.')
  matrix.value = next
  return next
}

function clampOperationRows() {
  const lastRow = rows.value - 1
  addTarget.value = Math.min(addTarget.value, lastRow)
  addSource.value = Math.min(addSource.value, lastRow)
  swapFirst.value = Math.min(swapFirst.value, lastRow)
  swapSecond.value = Math.min(swapSecond.value, lastRow)
  scaleRow.value = Math.min(scaleRow.value, lastRow)
  rectanglePivotRow.value = Math.min(rectanglePivotRow.value, lastRow)
  rectangleTargetRow.value = Math.min(rectangleTargetRow.value, lastRow)
  rectanglePivotCol.value = Math.min(rectanglePivotCol.value, cols.value - 1)
  rectangleTargetCol.value = Math.min(rectangleTargetCol.value, cols.value - 1)
  ensureRectangleTargets()
}

function ensureRectangleTargets() {
  if (rows.value > 1 && rectangleTargetRow.value === rectanglePivotRow.value) {
    rectangleTargetRow.value = rectanglePivotRow.value === 0 ? 1 : 0
  }
  if (cols.value > 1 && rectangleTargetCol.value === rectanglePivotCol.value) {
    rectangleTargetCol.value = rectanglePivotCol.value === 0 ? 1 : 0
  }
}

function resizeMatrix(nextRows, nextCols) {
  try { readMatrixInputs() } catch { /* Preserve the latest valid values. */ }

  const resized = zeroMatrix(nextRows, nextCols)
  for (let row = 0; row < Math.min(rows.value, nextRows); row += 1) {
    for (let col = 0; col < Math.min(cols.value, nextCols); col += 1) {
      resized[row][col] = matrix.value[row][col]
    }
  }

  rows.value = nextRows
  cols.value = nextCols
  matrix.value = resized
  syncMatrixInputs()
  clampOperationRows()
  gaussResult.value = ''
  commitState(`Изменён размер матрицы: ${nextRows} × ${nextCols}`)
}

function commitState(description, operationValues = '') {
  history.value = history.value.slice(0, historyIndex.value + 1)
  history.value.push({
    description,
    operationValues,
    matrix: cloneMatrix(matrix.value),
    rows: rows.value,
    cols: cols.value,
    augmented: augmented.value,
  })
  historyIndex.value = history.value.length - 1
}

function matricesEqual(first, second) {
  if (first.length !== second.length) return false
  return first.every((row, rowIndex) => second[rowIndex]
    && row.length === second[rowIndex].length
    && row.every((cell, colIndex) => cell.equals(second[rowIndex][colIndex])))
}

function recordManualStateIfNeeded() {
  const current = history.value[historyIndex.value]
  const changed = !current
    || current.rows !== rows.value
    || current.cols !== cols.value
    || current.augmented !== augmented.value
    || !matricesEqual(current.matrix, matrix.value)

  if (!changed) return

  if (historyIndex.value === 0 && history.value.length === 1) {
    history.value[0] = {
      description: 'Исходная матрица',
      matrix: cloneMatrix(matrix.value),
      rows: rows.value,
      cols: cols.value,
      augmented: augmented.value,
    }
  } else {
    commitState('Ручное редактирование матрицы')
  }
}

function restoreHistory(index) {
  if (index < 0 || index >= history.value.length) return
  const snapshot = history.value[index]
  historyIndex.value = index
  rows.value = snapshot.rows
  cols.value = snapshot.cols
  augmented.value = snapshot.augmented
  matrix.value = cloneMatrix(snapshot.matrix)
  syncMatrixInputs()
  clampOperationRows()
  gaussResult.value = ''
}

function rankOf(source) {
  const work = cloneMatrix(source)
  const rowCount = work.length
  const colCount = work[0]?.length || 0
  let pivotRow = 0

  for (let col = 0; col < colCount && pivotRow < rowCount; col += 1) {
    let pivot = pivotRow
    while (pivot < rowCount && work[pivot][col].isZero()) pivot += 1
    if (pivot === rowCount) continue

    [work[pivotRow], work[pivot]] = [work[pivot], work[pivotRow]]
    const pivotValue = work[pivotRow][col]
    for (let row = pivotRow + 1; row < rowCount; row += 1) {
      if (work[row][col].isZero()) continue
      const factor = work[row][col].div(pivotValue)
      for (let currentCol = col; currentCol < colCount; currentCol += 1) {
        work[row][currentCol] = work[row][currentCol].sub(factor.mul(work[pivotRow][currentCol]))
      }
    }
    pivotRow += 1
  }

  return pivotRow
}

function determinantOf(source) {
  if (source.length === 0 || source.length !== source[0].length) return null

  const work = cloneMatrix(source)
  let determinant = Fraction.one()
  let sign = 1

  for (let col = 0; col < work.length; col += 1) {
    let pivot = col
    while (pivot < work.length && work[pivot][col].isZero()) pivot += 1
    if (pivot === work.length) return Fraction.zero()

    if (pivot !== col) {
      [work[col], work[pivot]] = [work[pivot], work[col]]
      sign *= -1
    }

    const pivotValue = work[col][col]
    determinant = determinant.mul(pivotValue)
    for (let row = col + 1; row < work.length; row += 1) {
      if (work[row][col].isZero()) continue
      const factor = work[row][col].div(pivotValue)
      for (let currentCol = col; currentCol < work.length; currentCol += 1) {
        work[row][currentCol] = work[row][currentCol].sub(factor.mul(work[col][currentCol]))
      }
    }
  }

  return sign === -1 ? determinant.neg() : determinant
}

function safeFactorString(value, fallback = 'k') {
  try { return Fraction.parse(value).toString() } catch { return fallback }
}

function formatCoefficient(value) {
  if (value === '1') return ''
  if (value === '-1') return '−'
  return value.replace('-', '−')
}

function rowToText(row) {
  return `[ ${row.map((cell) => cell.toString()).join('  ')} ]`
}

function addOperationValues(before, after, target, source, factor) {
  const factorString = factor.toString()
  const sign = factorString.startsWith('-') ? '−' : '+'
  const absolute = factorString.startsWith('-') ? factorString.slice(1) : factorString
  const multiplier = absolute === '1' ? '' : `${absolute.replace('-', '−')} × `
  return `${rowToText(before[target])} ${sign} ${multiplier}${rowToText(before[source])} = ${rowToText(after[target])}`
}

function swapOperationValues(before, first, second) {
  return `${rowToText(before[first])} ↔ ${rowToText(before[second])}`
}

function scaleOperationValues(before, after, row, factor) {
  return `${factor.toString().replace('-', '−')} × ${rowToText(before[row])} = ${rowToText(after[row])}`
}

function applyAdd() {
  try {
    readMatrixInputs({ normalize: true })
    recordManualStateIfNeeded()
    if (addTarget.value === addSource.value) throw new Error('Выберите разные строки.')

    const factor = Fraction.parse(addFactor.value)
    const before = cloneMatrix(matrix.value)
    matrix.value[addTarget.value] = matrix.value[addTarget.value].map((cell, col) => (
      cell.add(factor.mul(matrix.value[addSource.value][col]))
    ))
    syncMatrixInputs()
    gaussResult.value = ''

    const factorString = factor.toString()
    const sign = factorString.startsWith('-') ? '−' : '+'
    const absolute = factorString.startsWith('-') ? factorString.slice(1) : factorString
    commitState(
      `${rowName(addTarget.value)} ← ${rowName(addTarget.value)} ${sign} ${formatCoefficient(absolute)}${rowName(addSource.value)}`,
      addOperationValues(before, matrix.value, addTarget.value, addSource.value, factor),
    )
    showToast('Преобразование применено.')
  } catch (error) {
    showToast(error.message, 'error')
  }
}

function applySwap() {
  try {
    readMatrixInputs({ normalize: true })
    recordManualStateIfNeeded()
    if (swapFirst.value === swapSecond.value) throw new Error('Выберите разные строки.')

    const before = cloneMatrix(matrix.value)
    [matrix.value[swapFirst.value], matrix.value[swapSecond.value]] = [
      matrix.value[swapSecond.value],
      matrix.value[swapFirst.value],
    ]
    syncMatrixInputs()
    gaussResult.value = ''
    commitState(
      `${rowName(swapFirst.value)} ↔ ${rowName(swapSecond.value)}`,
      swapOperationValues(before, swapFirst.value, swapSecond.value),
    )
    showToast('Строки переставлены.')
  } catch (error) {
    showToast(error.message, 'error')
  }
}

function applyScale() {
  try {
    readMatrixInputs({ normalize: true })
    recordManualStateIfNeeded()
    const factor = Fraction.parse(scaleFactor.value)
    if (factor.isZero()) throw new Error('Элементарное преобразование требует ненулевого множителя.')

    const before = cloneMatrix(matrix.value)
    matrix.value[scaleRow.value] = matrix.value[scaleRow.value].map((cell) => factor.mul(cell))
    syncMatrixInputs()
    gaussResult.value = ''
    commitState(
      `${rowName(scaleRow.value)} ← ${formatCoefficient(factor.toString())}${rowName(scaleRow.value)}`,
      scaleOperationValues(before, matrix.value, scaleRow.value, factor),
    )
    showToast('Строка умножена.')
  } catch (error) {
    showToast(error.message, 'error')
  }
}

function applyRectangleRule() {
  try {
    readMatrixInputs({ normalize: true })
    recordManualStateIfNeeded()
    const pivot = matrix.value[rectanglePivotRow.value][rectanglePivotCol.value]
    if (pivot.isZero()) throw new Error('Опорный элемент не может быть равен нулю.')
    if (rectanglePivotRow.value === rectangleTargetRow.value) throw new Error('Выберите разные строки.')

    const before = cloneMatrix(matrix.value)
    const factor = matrix.value[rectangleTargetRow.value][rectanglePivotCol.value].neg().div(pivot)
    matrix.value[rectangleTargetRow.value] = matrix.value[rectangleTargetRow.value].map((cell, col) => (
      cell.add(factor.mul(matrix.value[rectanglePivotRow.value][col]))
    ))
    syncMatrixInputs()
    gaussResult.value = ''
    commitState(
      `${rowName(rectangleTargetRow.value)} ← ${rowName(rectangleTargetRow.value)} ${factor.toString().startsWith('-') ? '−' : '+'} ${formatCoefficient(factor.toString().replace('-', ''))}${rowName(rectanglePivotRow.value)}`,
      addOperationValues(before, matrix.value, rectangleTargetRow.value, rectanglePivotRow.value, factor),
    )
    showToast('Шаг правила прямоугольника применён к основной матрице.')
  } catch (error) {
    showToast(error.message, 'error')
  }
}

function calculateRrefSteps(source) {
  const result = cloneMatrix(source)
  const steps = []
  let pivotRow = 0
  const pivotColumnCount = augmented.value && cols.value > 1 ? cols.value - 1 : cols.value

  for (let col = 0; col < pivotColumnCount && pivotRow < rows.value; col += 1) {
    let pivot = pivotRow
    while (pivot < rows.value && result[pivot][col].isZero()) pivot += 1
    if (pivot === rows.value) continue

    if (pivot !== pivotRow) {
      const before = cloneMatrix(result)
      [result[pivotRow], result[pivot]] = [result[pivot], result[pivotRow]]
      steps.push({
        description: `${rowName(pivotRow)} ↔ ${rowName(pivot)}`,
        operationValues: swapOperationValues(before, pivotRow, pivot),
        matrix: cloneMatrix(result),
      })
    }

    const pivotValue = result[pivotRow][col]
    if (!pivotValue.isOne()) {
      const factor = Fraction.one().div(pivotValue)
      const before = cloneMatrix(result)
      result[pivotRow] = result[pivotRow].map((cell) => factor.mul(cell))
      steps.push({
        description: `${rowName(pivotRow)} ← ${formatCoefficient(factor.toString())}${rowName(pivotRow)}`,
        operationValues: scaleOperationValues(before, result, pivotRow, factor),
        matrix: cloneMatrix(result),
      })
    }

    for (let row = 0; row < rows.value; row += 1) {
      if (row === pivotRow || result[row][col].isZero()) continue
      const factor = result[row][col].neg()
      const before = cloneMatrix(result)
      result[row] = result[row].map((cell, currentCol) => cell.add(factor.mul(result[pivotRow][currentCol])))
      const factorString = factor.toString()
      const sign = factorString.startsWith('-') ? '−' : '+'
      const absolute = factorString.startsWith('-') ? factorString.slice(1) : factorString
      steps.push({
        description: `${rowName(row)} ← ${rowName(row)} ${sign} ${formatCoefficient(absolute)}${rowName(pivotRow)}`,
        operationValues: addOperationValues(before, result, row, pivotRow, factor),
        matrix: cloneMatrix(result),
      })
    }
    pivotRow += 1
  }

  return steps
}

function systemResult(source) {
  if (!augmented.value || cols.value < 2) return ''

  const variableCount = cols.value - 1
  const coefficientMatrix = source.map((row) => row.slice(0, -1))
  const rankA = rankOf(coefficientMatrix)
  const rankAugmented = rankOf(source)

  if (rankA < rankAugmented) return 'Итог: система несовместна — решений нет.'
  if (rankA < variableCount) return 'Итог: система имеет бесконечно много решений.'

  const values = Array.from({ length: variableCount }, (_, col) => {
    const row = source.find((candidate) => candidate[col].isOne()
      && candidate.slice(0, variableCount).every((cell, index) => index === col || cell.isZero()))
    return row ? row[variableCount].toString().replace('-', '−') : '—'
  })
  return `Итог: ${values.map((value, index) => `x${index + 1} = ${value}`).join(', ')}`
}

function applyRref() {
  try {
    readMatrixInputs({ normalize: true })
    recordManualStateIfNeeded()
    const steps = calculateRrefSteps(matrix.value)
    if (steps.length === 0) {
      gaussResult.value = systemResult(matrix.value)
      showToast('Матрица уже находится в приведённом ступенчатом виде.')
      return
    }

    steps.forEach((step) => {
      matrix.value = cloneMatrix(step.matrix)
      commitState(step.description, step.operationValues)
    })
    syncMatrixInputs()
    gaussResult.value = systemResult(matrix.value)
    showToast(`RREF построен: ${steps.length} шагов.`)
  } catch (error) {
    showToast(error.message, 'error')
  }
}

function setExample() {
  rows.value = 3
  cols.value = 3
  augmented.value = false
  matrix.value = exampleMatrix()
  history.value = []
  historyIndex.value = -1
  gaussResult.value = ''
  syncMatrixInputs()
  clampOperationRows()
  commitState('Исходная матрица')
  showToast('Загружен пример из текущей задачи.')
}

function setGaussExample() {
  rows.value = 3
  cols.value = 4
  augmented.value = true
  matrix.value = [
    [new Fraction(1n), new Fraction(1n), new Fraction(1n), new Fraction(6n)],
    [new Fraction(2n), new Fraction(-1n), new Fraction(1n), new Fraction(3n)],
    [new Fraction(1n), new Fraction(2n), new Fraction(-1n), new Fraction(2n)],
  ]
  rectanglePivotRow.value = 0
  rectanglePivotCol.value = 0
  rectangleTargetRow.value = 1
  rectangleTargetCol.value = 1
  gaussResult.value = ''
  history.value = []
  historyIndex.value = -1
  syncMatrixInputs()
  commitState('Исходная система для метода Гаусса')
  showToast('Загружен единый пример для правила прямоугольника и метода Гаусса.')
}

function clearMatrix() {
  matrix.value = zeroMatrix(rows.value, cols.value)
  syncMatrixInputs()
  gaussResult.value = ''
  commitState('Матрица очищена')
  showToast('Матрица очищена.')
}

function resetAll() {
  rows.value = 3
  cols.value = 3
  augmented.value = false
  matrix.value = zeroMatrix(3, 3)
  history.value = []
  historyIndex.value = -1
  gaussResult.value = ''
  syncMatrixInputs()
  clampOperationRows()
  commitState('Новая матрица')
  showToast('Создана новая матрица 3 × 3.')
}

function toggleAugmented() {
  syncMatrixInputs()
  gaussResult.value = ''
  commitState(augmented.value ? 'Включена расширенная матрица' : 'Выключена расширенная матрица')
}

function normalizeMatrix() {
  try {
    readMatrixInputs({ normalize: true })
    syncMatrixInputs()
    showToast('Значения приведены к точным дробям.')
  } catch (error) {
    showToast(error.message, 'error')
  }
}

function matrixToText(source, isAugmented = augmented.value) {
  return source.map((row) => {
    const values = row.map((cell) => cell.toString())
    if (isAugmented && values.length > 1) values.splice(values.length - 1, 0, '│')
    return `[ ${values.join('  ')} ]`
  }).join('\n')
}

function historyRows(entry) {
  return matrixToText(entry.matrix, entry.augmented).split('\n')
}

async function writeToClipboard(text) {
  if (navigator.clipboard && window.isSecureContext) {
    await navigator.clipboard.writeText(text)
    return
  }

  const textarea = document.createElement('textarea')
  textarea.value = text
  textarea.setAttribute('readonly', '')
  textarea.style.position = 'fixed'
  textarea.style.opacity = '0'
  document.body.appendChild(textarea)
  textarea.select()
  const copied = document.execCommand('copy')
  textarea.remove()
  if (!copied) throw new Error('Браузер заблокировал доступ к буферу обмена.')
}

async function copyHistory() {
  try {
    if (history.value.length <= 1) throw new Error('История пока пуста.')
    const lines = ['Matrix Lab — история преобразований', '']
    history.value.forEach((entry, index) => {
      lines.push(index === 0 ? 'Исходная матрица' : `Шаг ${index}: ${entry.description}`)
      lines.push(matrixToText(entry.matrix, entry.augmented))
      lines.push('')
    })
    await writeToClipboard(lines.join('\n'))
    showToast('История скопирована в буфер обмена.')
  } catch (error) {
    showToast(error.message || 'Не удалось скопировать историю.', 'error')
  }
}

function clearHistory() {
  history.value = []
  historyIndex.value = -1
  commitState('Текущее состояние')
  showToast('История очищена.')
}

function onKeydown(event) {
  const modifier = event.ctrlKey || event.metaKey
  if (!modifier) return

  if (event.key.toLowerCase() === 'z' && !event.shiftKey) {
    event.preventDefault()
    restoreHistory(historyIndex.value - 1)
  } else if (event.key.toLowerCase() === 'y' || (event.key.toLowerCase() === 'z' && event.shiftKey)) {
    event.preventDefault()
    restoreHistory(historyIndex.value + 1)
  }
}

onMounted(() => {
  syncMatrixInputs()
  commitState('Исходная матрица')
  document.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  clearTimeout(toastTimeout)
  document.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <main class="app-shell">
    <section class="workspace">
      <div class="stack">
        <article class="panel matrix-panel" :class="{ pinned: matrixPinned }">
          <div class="panel-header">
            <label class="switch-label pin-label">
              <input v-model="matrixPinned" type="checkbox">
              <span class="switch-track" aria-hidden="true"><span class="switch-knob" /></span>
              Закрепить
            </label>
            <div class="dimension-controls">
              <div class="dimension-group" aria-label="Количество строк">
                <span>Строки</span>
                <button class="icon-btn" type="button" aria-label="Уменьшить число строк" :disabled="rows <= MIN_SIZE" @click="resizeMatrix(rows - 1, cols)">−</button>
                <strong class="dimension-value">{{ rows }}</strong>
                <button class="icon-btn" type="button" aria-label="Увеличить число строк" :disabled="rows >= MAX_ROWS" @click="resizeMatrix(rows + 1, cols)">+</button>
              </div>
              <div class="dimension-group" aria-label="Количество столбцов">
                <span>Столбцы</span>
                <button class="icon-btn" type="button" aria-label="Уменьшить число столбцов" :disabled="cols <= MIN_SIZE" @click="resizeMatrix(rows, cols - 1)">−</button>
                <strong class="dimension-value">{{ cols }}</strong>
                <button class="icon-btn" type="button" aria-label="Увеличить число столбцов" :disabled="cols >= MAX_COLS" @click="resizeMatrix(rows, cols + 1)">+</button>
              </div>
              <label class="switch-label">
                <input v-model="augmented" type="checkbox" @change="toggleAugmented">
                <span class="switch-track" aria-hidden="true"><span class="switch-knob" /></span>
                Расширенная
              </label>
            </div>
          </div>

          <div class="matrix-stage">
            <div class="matrix-wrap">
              <div class="matrix-grid" :style="{ gridTemplateColumns: `repeat(${cols}, minmax(0, auto))` }" aria-label="Редактор матрицы">
                <template v-for="(row, rowIndex) in matrixInputs" :key="rowIndex">
                  <input
                    v-for="(_, colIndex) in row"
                    :key="`${rowIndex}-${colIndex}`"
                    v-model="matrixInputs[rowIndex][colIndex]"
                    class="matrix-cell"
                    :class="matrixCellClass(rowIndex, colIndex)"
                    inputmode="decimal"
                    autocomplete="off"
                    :aria-label="`Строка ${rowIndex + 1}, столбец ${colIndex + 1}`"
                    @input="onMatrixInput(rowIndex, colIndex)"
                    @blur="normalizeCell(rowIndex, colIndex)"
                  >
                </template>
              </div>
            </div>
          </div>

          <div class="metrics" aria-live="polite">
            <div class="metric">
              <span class="metric-label">r(A) =</span>
              <strong class="metric-value">{{ metrics.rank.value }}</strong>
            </div>
            <div class="metric">
              <span class="metric-label">det(A) =</span>
              <strong class="metric-value" :class="metrics.determinant.className">{{ metrics.determinant.value }}</strong>
            </div>
            <div class="metric">
              <span class="metric-label">Система:</span>
              <strong class="metric-value" :class="metrics.system.className">{{ metrics.system.value }}</strong>
            </div>
          </div>
        </article>

        <article class="panel">
          <div class="panel-body">
            <div class="tabs" role="tablist" aria-label="Вид операции">
              <button class="tab" :class="{ active: activeTab === 'add' }" type="button" role="tab" :aria-selected="activeTab === 'add'" @click="activeTab = 'add'">Прибавить строку</button>
              <button class="tab" :class="{ active: activeTab === 'swap' }" type="button" role="tab" :aria-selected="activeTab === 'swap'" @click="activeTab = 'swap'">Поменять местами</button>
              <button class="tab" :class="{ active: activeTab === 'scale' }" type="button" role="tab" :aria-selected="activeTab === 'scale'" @click="activeTab = 'scale'">Умножить строку</button>
            </div>

            <section v-show="activeTab === 'add'" class="operation-view">
              <div class="formula-box">{{ addFormula }}</div>
              <div class="form-grid three">
                <div class="field">
                  <label for="addTarget">Изменить</label>
                  <select id="addTarget" v-model.number="addTarget"><option v-for="option in rowOptions" :key="option.value" :value="option.value">{{ option.label }}</option></select>
                </div>
                <div class="field">
                  <label for="addFactor">Множитель</label>
                  <input id="addFactor" v-model="addFactor" inputmode="decimal" autocomplete="off">
                </div>
                <div class="field">
                  <label for="addSource">Прибавить</label>
                  <select id="addSource" v-model.number="addSource"><option v-for="option in rowOptions" :key="option.value" :value="option.value">{{ option.label }}</option></select>
                </div>
              </div>
              <button class="btn primary full-width" type="button" @click="applyAdd">Применить преобразование</button>
            </section>

            <section v-show="activeTab === 'swap'" class="operation-view">
              <div class="formula-box">{{ swapFormula }}</div>
              <div class="form-grid">
                <div class="field">
                  <label for="swapFirst">Первая строка</label>
                  <select id="swapFirst" v-model.number="swapFirst"><option v-for="option in rowOptions" :key="option.value" :value="option.value">{{ option.label }}</option></select>
                </div>
                <div class="field">
                  <label for="swapSecond">Вторая строка</label>
                  <select id="swapSecond" v-model.number="swapSecond"><option v-for="option in rowOptions" :key="option.value" :value="option.value">{{ option.label }}</option></select>
                </div>
              </div>
              <button class="btn primary full-width" type="button" @click="applySwap">Поменять строки</button>
            </section>

            <section v-show="activeTab === 'scale'" class="operation-view">
              <div class="formula-box">{{ scaleFormula }}</div>
              <div class="form-grid">
                <div class="field">
                  <label for="scaleRow">Строка</label>
                  <select id="scaleRow" v-model.number="scaleRow"><option v-for="option in rowOptions" :key="option.value" :value="option.value">{{ option.label }}</option></select>
                </div>
                <div class="field">
                  <label for="scaleFactor">Ненулевой множитель</label>
                  <input id="scaleFactor" v-model="scaleFactor" inputmode="decimal" autocomplete="off">
                </div>
              </div>
              <button class="btn primary full-width" type="button" @click="applyScale">Умножить строку</button>
            </section>

            <div class="operation-actions">
              <button class="btn success" type="button" @click="applyRref">Привести к RREF</button>
              <button class="btn" type="button" @click="normalizeMatrix">Нормализовать ввод</button>
            </div>

            <div class="notice">
              <span aria-hidden="true">i</span>
              <span>Прибавление кратной другой строки не меняет определитель. Перестановка меняет его знак, а умножение строки на <em>k</em> умножает определитель на <em>k</em>.</span>
            </div>
          </div>
        </article>

        <article v-if="rows > 1 && cols > 1" class="panel rectangle-rule-panel">
          <div class="panel-body">
            <p class="rule-kicker">Метод Гаусса</p>
            <h2>Правило прямоугольника</h2>
            <div class="rule-controls">
              <label class="field">Опорная строка<select v-model.number="rectanglePivotRow" @change="ensureRectangleTargets"><option v-for="option in rowOptions" :key="option.value" :value="option.value">{{ option.label }}</option></select></label>
              <label class="field">Опорный столбец<select v-model.number="rectanglePivotCol" @change="ensureRectangleTargets"><option v-for="col in cols" :key="col" :value="col - 1">C{{ col }}</option></select></label>
              <label class="field">Строка элемента<select v-model.number="rectangleTargetRow"><option v-for="option in rowOptions" :key="option.value" :value="option.value" :disabled="option.value === rectanglePivotRow">{{ option.label }}</option></select></label>
              <label class="field">Столбец элемента<select v-model.number="rectangleTargetCol"><option v-for="col in cols" :key="col" :value="col - 1" :disabled="col - 1 === rectanglePivotCol">C{{ col }}</option></select></label>
            </div>

            <p v-if="rectangleRule" class="rule-formula">a′<sub>{{ rectangleTargetRow + 1 }},{{ rectangleTargetCol + 1 }}</sub> = {{ rectangleRule.target.toString().replace('-', '−') }} − ({{ rectangleRule.rowValue.toString().replace('-', '−') }} × {{ rectangleRule.columnValue.toString().replace('-', '−') }}) / {{ rectangleRule.pivot.toString().replace('-', '−') }} = <strong>{{ rectangleRule.result.toString().replace('-', '−') }}</strong></p>
            <p v-else class="rule-formula rule-error">Опорный элемент должен быть ненулевым.</p>
            <button class="btn primary" type="button" @click="applyRectangleRule">Применить шаг к матрице</button>
          </div>
        </article>

        <article v-if="gaussResult" class="panel gauss-result-panel">
          <div class="panel-body"><p class="rule-kicker">Решение системы</p><strong>{{ gaussResult }}</strong></div>
        </article>
      </div>

      <div class="history-sidebar">
        <aside class="panel">
          <div class="panel-header">
            <div class="history-controls">
              <button class="icon-btn" type="button" aria-label="Отменить" :disabled="historyIndex <= 0" @click="restoreHistory(historyIndex - 1)">↶</button>
              <button class="icon-btn" type="button" aria-label="Вернуть" :disabled="historyIndex >= history.length - 1" @click="restoreHistory(historyIndex + 1)">↷</button>
            </div>
          </div>
          <div class="panel-body">
            <div class="history-list">
              <div v-if="history.length <= 1" class="history-empty">После первого преобразования здесь появятся все шаги решения.</div>
              <article v-for="entry in historyEntries" v-else :key="entry.index" class="history-item" :class="{ current: entry.index === historyIndex }" @click="restoreHistory(entry.index)">
                <div class="history-head">
                  <span class="step-label">{{ entry.index }}</span>
                  <div class="history-description">
                    <span class="history-operation">{{ entry.description }}</span>
                    <span v-if="entry.operationValues" class="history-operation-values">{{ entry.operationValues }}</span>
                  </div>
                </div>
                <div class="history-matrix">
                  <div v-for="(line, lineIndex) in historyRows(entry)" :key="lineIndex" class="history-row">{{ line }}</div>
                </div>
              </article>
            </div>
            <div class="history-footer">
              <button class="btn" type="button" @click="copyHistory">Скопировать шаги</button>
              <button class="btn danger" type="button" @click="clearHistory">Очистить историю</button>
            </div>
          </div>
        </aside>

        <div class="history-primary-actions" aria-label="Основные действия">
          <button class="btn" type="button" @click="setExample">Пример матрицы</button>
          <button class="btn" type="button" @click="setGaussExample">Пример Гаусса</button>
          <button class="btn" type="button" @click="clearMatrix">Очистить</button>
          <button class="btn danger" type="button" @click="resetAll">Сбросить</button>
        </div>
      </div>
    </section>
  </main>

  <div class="toast" :class="{ show: toast.visible, error: toast.type === 'error' }" role="status" aria-live="polite">{{ toast.message }}</div>
</template>

<style>
:root { color-scheme: dark; --bg: #090d18; --panel: rgba(18, 25, 43, .78); --text: #f4f7ff; --muted: #9ca8c7; --line: rgba(255, 255, 255, .105); --accent: #7c8cff; --accent-2: #4dd4ac; --danger: #ff7285; --warning: #ffcc66; --shadow: 0 24px 70px rgba(0, 0, 0, .34); --radius: 20px; }
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body { margin: 0; min-height: 100vh; font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: radial-gradient(circle at 8% 8%, rgba(124, 140, 255, .2), transparent 28rem), radial-gradient(circle at 88% 18%, rgba(77, 212, 172, .12), transparent 25rem), linear-gradient(145deg, #080b14 0%, #0a1020 55%, #080b14 100%); color: var(--text); }
button, input, select { font: inherit; } button { color: inherit; }
.app-shell { width: min(1440px, calc(100% - 32px)); margin: 0 auto; padding: 30px 0 50px; }
.dimension-controls, .dimension-group, .switch-label, .panel-header, .btn, .notice, .history-head, .history-controls { display: flex; align-items: center; }
.btn { justify-content: center; gap: 8px; border: 1px solid var(--line); background: rgba(255, 255, 255, .055); border-radius: 12px; padding: 10px 14px; min-height: 42px; cursor: pointer; transition: transform 160ms ease, border-color 160ms ease, background 160ms ease, opacity 160ms ease; font-weight: 700; }.btn:hover:not(:disabled) { transform: translateY(-1px); border-color: rgba(124, 140, 255, .56); background: rgba(124, 140, 255, .12); }.btn:focus-visible, input:focus-visible, select:focus-visible { outline: 3px solid rgba(124, 140, 255, .35); outline-offset: 2px; }.btn:disabled, .icon-btn:disabled { opacity: .38; cursor: not-allowed; }.btn.primary { border-color: transparent; background: linear-gradient(135deg, #6f80ff, #8e9cff); color: #070b15; box-shadow: 0 10px 30px rgba(124, 140, 255, .2); }.btn.primary:hover:not(:disabled) { background: linear-gradient(135deg, #7c8cff, #a4afff); }.btn.success { border-color: rgba(77, 212, 172, .28); background: rgba(77, 212, 172, .1); }.btn.danger:hover:not(:disabled) { border-color: rgba(255, 114, 133, .45); background: rgba(255, 114, 133, .1); }.full-width { width: 100%; }
.workspace { display: grid; grid-template-columns: minmax(0, 1.45fr) minmax(330px, .78fr); gap: 20px; align-items: start; }.stack, .history-sidebar { display: grid; gap: 20px; }.history-primary-actions { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; }.panel { overflow: hidden; border: 1px solid var(--line); border-radius: var(--radius); background: var(--panel); backdrop-filter: blur(18px); box-shadow: var(--shadow); }.panel-header { justify-content: flex-end; gap: 16px; flex-wrap: wrap; padding: 18px 20px; border-bottom: 1px solid var(--line); }.panel-body { padding: 20px; }
.dimension-controls { gap: 10px; flex-wrap: wrap; }.dimension-group { gap: 8px; border: 1px solid var(--line); border-radius: 12px; padding: 5px; background: rgba(255, 255, 255, .045); }.dimension-group span { padding-left: 7px; color: var(--muted); font-size: .78rem; }.icon-btn { width: 32px; height: 32px; border: 0; border-radius: 9px; background: rgba(255, 255, 255, .06); cursor: pointer; transition: background 160ms ease, transform 160ms ease; }.icon-btn:hover:not(:disabled) { background: rgba(124, 140, 255, .18); transform: translateY(-1px); }.dimension-value { min-width: 22px; text-align: center; font-variant-numeric: tabular-nums; font-weight: 800; }.switch-label { gap: 9px; color: var(--muted); font-size: .82rem; cursor: pointer; user-select: none; }.switch-label input { position: absolute; opacity: 0; pointer-events: none; }.switch-track { width: 40px; height: 23px; border: 1px solid var(--line); border-radius: 999px; padding: 3px; background: rgba(255, 255, 255, .12); transition: background 160ms ease; }.switch-knob { display: block; width: 15px; height: 15px; border-radius: 50%; background: #fff; transition: transform 160ms ease; }.switch-label input:checked + .switch-track { background: rgba(77, 212, 172, .38); }.switch-label input:checked + .switch-track .switch-knob { transform: translateX(17px); }
.matrix-stage { display: grid; place-items: center; min-height: 220px; padding: 18px 14px 16px; overflow-x: auto; }.matrix-wrap { position: relative; display: inline-block; padding: 8px 18px; }.matrix-wrap::before, .matrix-wrap::after { content: ''; position: absolute; top: 2px; bottom: 2px; width: 11px; border: 2px solid rgba(244, 247, 255, .72); pointer-events: none; }.matrix-wrap::before { left: 0; border-right: 0; border-radius: 7px 0 0 7px; }.matrix-wrap::after { right: 0; border-left: 0; border-radius: 0 7px 7px 0; }.matrix-grid { display: grid; gap: 7px; align-items: center; justify-items: center; }.matrix-cell { width: clamp(48px, 6vw, 64px); height: 42px; border: 1px solid var(--line); border-radius: 9px; background: rgba(255, 255, 255, .055); color: var(--text); text-align: center; font-size: .92rem; font-weight: 760; font-variant-numeric: tabular-nums; transition: border-color 140ms ease, background 140ms ease, transform 140ms ease; }.matrix-cell:hover { border-color: rgba(124, 140, 255, .45); }.matrix-cell:focus { background: rgba(124, 140, 255, .09); transform: scale(1.015); }.matrix-cell.invalid { border-color: var(--danger); background: rgba(255, 114, 133, .08); }.matrix-cell.augmented { margin-left: 8px; box-shadow: -7px 0 0 -6px rgba(244, 247, 255, .45); }.matrix-help { padding: 0 18px 20px; color: var(--muted); text-align: center; font-size: .78rem; line-height: 1.5; }
.metrics { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 24px; padding: 0 20px 16px; }.metric { display: inline-flex; align-items: baseline; gap: 7px; min-width: 0; }.metric-label { color: var(--muted); font-size: .82rem; }.metric-value { overflow-wrap: anywhere; font-size: .95rem; font-weight: 820; }.metric-value.good { color: var(--accent-2); }.metric-value.warn { color: var(--warning); }.metric-value.bad { color: var(--danger); }
.tabs { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-bottom: 18px; padding: 6px; border: 1px solid var(--line); border-radius: 14px; background: rgba(255, 255, 255, .04); }.tab { border: 0; border-radius: 10px; padding: 10px 8px; background: transparent; color: var(--muted); cursor: pointer; font-size: .82rem; font-weight: 760; }.tab.active { background: rgba(124, 140, 255, .17); color: var(--text); box-shadow: inset 0 0 0 1px rgba(124, 140, 255, .22); }.formula-box { margin-bottom: 16px; border: 1px solid rgba(124, 140, 255, .22); border-radius: 14px; padding: 14px; background: rgba(124, 140, 255, .07); text-align: center; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-weight: 750; letter-spacing: -.02em; }.form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-bottom: 16px; }.form-grid.three { grid-template-columns: repeat(3, 1fr); }.field { display: grid; gap: 7px; }.field label { color: var(--muted); font-size: .75rem; font-weight: 650; }.field select, .field input { width: 100%; min-height: 44px; border: 1px solid var(--line); border-radius: 11px; padding: 9px 11px; background: rgba(255, 255, 255, .055); color: var(--text); }.operation-actions, .history-footer { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }.operation-actions { margin-top: 16px; }.notice { gap: 10px; align-items: flex-start; margin-top: 14px; border: 1px solid rgba(77, 212, 172, .22); border-radius: 13px; padding: 12px 13px; background: rgba(77, 212, 172, .065); color: #c8f8ea; font-size: .78rem; line-height: 1.48; }
.rectangle-rule-panel .panel-body { display: grid; gap: 15px; }.rule-kicker { margin: 0; color: var(--accent-2); font-size: .74rem; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; }.rectangle-rule-panel h2 { margin: -7px 0 0; font-size: 1.15rem; }.rule-intro { max-width: 700px; margin: 0; color: var(--muted); font-size: .84rem; line-height: 1.5; }.rule-controls { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; }.rule-controls .field { color: var(--muted); font-size: .75rem; font-weight: 650; }.rule-matrix-wrap { overflow-x: auto; }.rule-matrix { display: grid; width: min(100%, 540px); gap: 6px; }.rule-matrix span { min-width: 0; border: 1px solid var(--line); border-radius: 9px; padding: 10px 7px; background: rgba(255, 255, 255, .04); text-align: center; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-weight: 720; }.rule-matrix .pivot { border-color: rgba(124, 140, 255, .86); background: rgba(124, 140, 255, .25); }.rule-matrix .target { border-color: rgba(77, 212, 172, .85); background: rgba(77, 212, 172, .17); }.rule-matrix .helper { border-color: rgba(255, 204, 102, .78); background: rgba(255, 204, 102, .13); }.rule-matrix .augmented { box-shadow: -8px 0 0 -6px rgba(244, 247, 255, .45); }.rule-formula { margin: 0; overflow-x: auto; color: #d9e0f5; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: .86rem; line-height: 1.65; white-space: nowrap; }.rule-formula strong { color: var(--accent-2); }.rule-error { color: var(--warning); }
.history-controls { gap: 8px; }.history-list { display: grid; gap: 10px; max-height: 610px; overflow: auto; padding-right: 4px; }.history-empty { border: 1px dashed var(--line); border-radius: 14px; padding: 28px 18px; color: var(--muted); text-align: center; font-size: .83rem; line-height: 1.5; }.history-item { border: 1px solid var(--line); border-radius: 14px; padding: 13px; background: rgba(255, 255, 255, .035); cursor: pointer; transition: border-color 150ms ease, background 150ms ease; }.history-item.current { border-color: rgba(124, 140, 255, .48); background: rgba(124, 140, 255, .09); }.history-head { align-items: flex-start; justify-content: space-between; gap: 10px; margin-bottom: 10px; }.step-label { display: grid; min-width: 24px; height: 24px; place-items: center; border-radius: 8px; background: rgba(124, 140, 255, .14); color: #c8ceff; font-size: .72rem; font-weight: 850; }.history-description { display: grid; flex: 1; gap: 3px; font-size: .8rem; line-height: 1.45; }.history-operation { font-weight: 720; }.history-operation-values { overflow-x: auto; color: var(--muted); font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: .7rem; white-space: nowrap; }.history-matrix { display: grid; gap: 4px; overflow-x: auto; border-radius: 10px; padding: 8px 10px; background: rgba(0, 0, 0, .18); color: #d8deef; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: .72rem; line-height: 1.3; }.history-row { white-space: pre; }.history-footer { margin-top: 16px; }
.toast { position: fixed; z-index: 20; bottom: 24px; left: 50%; max-width: min(92vw, 560px); translate: -50% 20px; border-radius: 12px; padding: 11px 15px; background: #eaf0ff; color: #10172a; opacity: 0; pointer-events: none; text-align: center; font-weight: 760; box-shadow: 0 16px 50px rgba(0, 0, 0, .35); transition: opacity 180ms ease, translate 180ms ease; }.toast.show { translate: -50% 0; opacity: 1; }.toast.error { background: #ffe8ec; color: #5c1421; }.kbd { display: inline-grid; min-width: 22px; height: 20px; place-items: center; border: 1px solid var(--line); border-radius: 5px; padding: 0 5px; background: rgba(255, 255, 255, .08); color: #dfe5f7; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: .68rem; }
.matrix-cell.rule-pivot-cell { border-color: rgba(124, 140, 255, .9); background: rgba(124, 140, 255, .23); }.matrix-cell.rule-target-cell { border-color: rgba(77, 212, 172, .88); background: rgba(77, 212, 172, .16); }.matrix-cell.rule-helper-cell { border-color: rgba(255, 204, 102, .8); background: rgba(255, 204, 102, .12); }.gauss-result-panel strong { color: var(--accent-2); }
.matrix-panel.pinned { position: sticky; top: 20px; z-index: 1; }.pin-label { margin-right: auto; }
@media (max-width: 980px) { .workspace { grid-template-columns: 1fr; }.matrix-panel.pinned { position: static; }.history-list { max-height: 480px; } }
@media (max-width: 680px) { .app-shell { width: min(100% - 20px, 1440px); padding-top: 18px; }.panel-header, .panel-body { padding-right: 14px; padding-left: 14px; }.matrix-stage { min-height: 190px; padding-inline: 6px; }.matrix-cell { width: 48px; height: 40px; }.metrics, .form-grid, .form-grid.three, .operation-actions, .history-footer, .tabs, .rule-controls { grid-template-columns: 1fr; }.metrics { padding-inline: 14px; }.tab { padding-inline: 12px; text-align: left; } }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { scroll-behavior: auto !important; transition: none !important; } }
</style>
