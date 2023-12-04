Неправильное форматирование:

            it.shortName.toString() == (Suppress::class.simpleName) &&
                    it.valueArgumentList
                        ?.arguments
                        ?.any { annotation -> annotation.text.trim('"') == name }
                    ?: false // idea formats it in the following way

==================
Отсутствие ран конфигурации для MACOSARM64 (M1)

==================

/**
 * [String.]
 * @see String.1 
 */
fun main() {
    println("TER")
}

===================
Форматирование в идее:

val a = 5 + 
    5 +
    6 +


val a = 
    5 +
        6 +
        7 +

===================
Автофиксинг в идее: "Check for instance is always"
@Suppress("UnsafeCallOnNullableType")
fun KtProperty.getDeclarationScope() =
    // FixMe: class body is missing here
    getParentOfType<KtBlockExpression>(true)
        .let { if (it is KtIfExpression) it.then!! else it }
        .let { if (it is KtTryExpression) it.tryBlock else it } <------- вот тут говорит, что всегда "false", а ставит true
        as KtBlockExpression?





