<script setup lang="ts">
import { h, ref } from "vue";
import Layout from "./components/Layout.vue";
import { components } from "./constants/appData";

const selectedComponent = ref<string | null>("Button");
const currentComponent = ref<any>(null);
const currentProps = ref<Record<string, any>>({});
const inputValue = ref("");

const componentMap: Record<string, () => Promise<any>> = {};
components.forEach(({ name }) => {
  componentMap[name] = () => import(`./components/${name}.vue`);
});

const loadComponent = (componentName: string) => {
  selectedComponent.value = componentName;
  componentMap[componentName]?.().then((comp) => {
    currentComponent.value = comp.default;

    switch (componentName) {
      case "Button":
        currentProps.value = { text: "Text Me", color: "primary" };
        break;
      case "InputField":
        currentProps.value = {
          id: "input1",
          label: "Enter Text",
          placeholder: "Type here...",
          value: inputValue.value,
          error: "",
          inputClass: "",
          "onUpdate:value": (val: string) => {
            inputValue.value = val;
          },
        };
        break;
      case "Card":
        currentProps.value = {
          title: "Card Title",
          content: "Card description...",
          image: "",
          actions: [
            {
              text: "OK",
              type: "primary",
              action: () => alert("OK clicked"),
            },
            {
              text: "Cancel",
              type: "secondary",
              action: () => alert("Cancel clicked"),
            },
          ],
        };
        break;
      case "Modal":
        currentProps.value = {
          title: "Confirmation",
          content: "Are you sure you want to continue?",
          isVisible: true,
          actions: [
            {
              text: "Yes",
              type: "primary",
              action: () => {
                alert("Confirmed!");
                currentProps.value.isVisible = false;
              },
            },
            {
              text: "No",
              type: "secondary",
              action: () => {
                alert("Cancelled.");
                currentProps.value.isVisible = false;
              },
            },
          ],
        };
        break;
      case "Dropdown":
        currentProps.value = {
          options: [
            { label: "Option 1", value: "1" },
            { label: "Option 2", value: "2" },
            { label: "Option 3", value: "3" },
          ],
          placeholder: "Choose one",
          selectedValue: "",
          "onUpdate:selectedValue": (val: string) => {
            console.log("Selected Value:", val);
          },
        };
        break;
      case "Tooltip":
        currentProps.value = {
          content: "This is a tooltip",
          default: () =>
            h(
              "span",
              { class: "underline text-blue-700 cursor-help" },
              "Hover me"
            ),
        };
        break;
      case "Spinner":
        currentProps.value = {
          isVisible: true,
          duration: 4000,
        };
        break;
      case "Breadcrumb":
        currentProps.value = {
          items: [
            { label: "Home", href: "#" },
            { label: "Library", href: "#" },
            { label: "Data" },
          ],
        };
        break;
      case "CheckboxGroup":
        currentProps.value = {
          options: [
            { label: "Option A", value: "a" },
            { label: "Option B", value: "b" },
            { label: "Option C", value: "c" },
          ],
          modelValue: [],
          "onUpdate:modelValue": (val: (string | number)[]) => {
            console.log("Selected checkboxes:", val);
          },
        };
        break;

      default:
        currentProps.value = {};
    }
  });
};

loadComponent("Button");
</script>

<template>
  <Layout :componentName="selectedComponent" @componentClicked="loadComponent">
    <div class="flex-1 p-6 bg-amber-500">
      <component :is="currentComponent" v-bind="currentProps">
        <span class="underline text-blue-700 cursor-help">Hover me</span>
      </component>
    </div>
  </Layout>
</template>
