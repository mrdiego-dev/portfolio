<script setup lang="ts">
  import type { ResumeJob, ResumeLocale } from "@/types/resume";

  const props = defineProps<{
    job: ResumeJob;
    locale: ResumeLocale;
  }>();

  const presentLabels: Record<ResumeLocale, string> = {
    en: "Present",
    es: "Actual",
  };

  const formatDate = (value?: string) => {
    if (!value) return presentLabels[props.locale];
    if (/^\d{4}$/.test(value)) return value;

    const match = /^(\d{4})-(\d{2})$/.exec(value);
    if (!match) return value;

    const date = new Date(Date.UTC(Number(match[1]), Number(match[2]) - 1, 1));
    const formattedDate = new Intl.DateTimeFormat(props.locale, {
      month: "long",
      year: "numeric",
      timeZone: "UTC",
    }).format(date);

    return formattedDate.charAt(0).toUpperCase() + formattedDate.slice(1);
  };

  const dateRange = computed(() => {
    return `${formatDate(props.job.start)} - ${formatDate(props.job.end)}`;
  });
</script>

<template>
  <li class="ms-4 mb-10">
    <div
      class="absolute -start-1.5 mt-1.5 h-3 w-3 rounded-full border border-white bg-gray-200 dark:border-gray-900 dark:bg-gray-700"
    ></div>

    <time class="text-light-gray mb-1 text-sm leading-none font-normal">
      {{ dateRange }}
    </time>

    <h3 class="text-lg">
      <span class="text-turquoise font-semibold">{{ job.employer }}</span>
      -
      <span>{{ job.position }}</span>
    </h3>

    <ul class="mt-2 ml-4 list-outside list-disc">
      <li v-for="achievement in job.highlights" :key="achievement" class="text-justify text-gray-400">
        {{ achievement }}
      </li>
    </ul>

    <div class="mt-3 flex flex-wrap gap-2">
      <div
        v-for="technology in job.keywords"
        :key="technology"
        class="bg-dark-turquoise/70 text-light-gray flex items-center rounded-full px-2 py-1 text-xs leading-4 font-medium"
      >
        {{ technology }}
      </div>
    </div>
  </li>
</template>
