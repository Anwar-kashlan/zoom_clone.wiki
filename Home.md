`"use client";

import { type JSX, useEffect, useRef, useState } from "react";
import { type DefaultValues, useForm } from "react-hook-form";
import { useTransition } from "react";
import { toast } from "sonner";
import { v4 as uuidv4 } from "uuid";
import { DialogComponent } from "@/components/shared/DialogComponent";
import {
  applySharedValuesToData,
  useReceiveSharedValues,
} from "@/hooks/use-form-value-sharing";
import { useConfigStore } from "@/store/ui-config";
import { useEntityById } from "@/lib/api/genericClientApi";
import { normalizeFormPayload } from "@/lib/utils/normalizeFormPayload";
import { SheetComponant } from "@/components/shared/SheetComponant";
import { GenericFormContent } from "./componants/generic-form-content";
import { isEqual } from "lodash-es";
import { cn } from "@/lib/utils";
import { UI_CONFIG } from "@/config/ui.config";
import DynamicFormTabs from "../tabs-forms/componants/DynamicFormTabs";

interface SelectSupport {
  data_type?: string;
  values?: customFieldsValues[];
}

interface TreeSupport {
  id: number;
  parent_id?: number;
}
type customFieldsValues = {
  id: number;
  value: string;
};
type customFields = {
  item_id: number;
  field_id: number;
  value_id: number | null;
  value: string | { id: number; value: string } | null;
  field: {
    id: number;
    name: string;
    data_type: ColumnType;
    kind: string;
    values?: customFieldsValues[];
  };
  values: customFieldsValues[];
};

export function GenericForm<T extends { id: number; [key: string]: unknown }>({
  mode,
  isOpen,
  setIsOpen,
  onSuccess,
  formConfig,
  fields,
  action,
  itemId,
  endpoint,
  title,
  viewPort = "dialog",
  layoutType,
  formId,
}: GenericFormProps<T>): JSX.Element | undefined {
  const [isPending, startTransition] = useTransition();
  const [internalMode, setInternalMode] = useState<string>(mode);
  const [refreshKey, setRefreshKey] = useState<number>(0);
  const dialogActionRef = useRef<"close" | "new" | null>(null);
  const [uniqueFormId] = useState(() => formId || `dialog-form-${uuidv4()}`);

  const { publicTexts } = useConfigStore();

  const { data, isLoading } = useEntityById({
    endpoint: endpoint || "",
    id: itemId,
  });
  const item = data?.data;

  const form = useForm<Partial<T>>({
    defaultValues: {} as DefaultValues<Partial<T>>,
  });

  useEffect(() => {
    if (!isOpen) {
      form.reset({});
      setRefreshKey(0);
      return;
    }

    if (internalMode === "create") {
      form.reset({});
      setRefreshKey((prev) => prev + 1);
      return;
    }

    if (
      (internalMode === "update" || internalMode === "view") &&
      item &&
      !isLoading
    ) {
      const processedItem = JSON.parse(JSON.stringify(item)) as Partial<T> & {
        custom_fields?: customFields[];
      };

      const maybeSelectableFields = processedItem.custom_fields || [];

      maybeSelectableFields.forEach((field: customFields, index: number) => {
        const dataType = field?.field?.data_type;
        const fieldValues = field?.values;

        console.log("fieldValues", fieldValues);

        if (dataType === "select" && Array.isArray(fieldValues)) {
          const valuesWithIds = fieldValues.map((val: customFieldsValues) => ({
            ...val,
            id: val.id ?? uuidv4(),
          }));

          processedItem.custom_fields![index].field = {
            ...processedItem.custom_fields![index].field,
            values: valuesWithIds,
          };

          if (field.value_id !== undefined && field.value_id !== null) {
            const selectedOption = valuesWithIds.find(
              (v) => v.id === field.value_id
            );

            if (selectedOption) {
              processedItem.custom_fields![index].value = {
                id: selectedOption.id,
                value: selectedOption.value,
              };
            } else {
              processedItem.custom_fields![index].value = "";
            }
          } else {
            processedItem.custom_fields![index].value = "";
          }
        } else {
          // Handle non-select types
          if (field.value === undefined || field.value === null) {
            const defaultValues: Record<string, unknown> = {
              text: "",
              memo: "",
              boolean: false,
              date: null,
              date_range: { from: null, to: null },
              image: null,
              select: null,
            };

            if (dataType && defaultValues[dataType] !== undefined) {
              processedItem.custom_fields![index].value = defaultValues[
                dataType
              ] as string | { id: number; value: string } | null;
            } else {
              processedItem.custom_fields![index].value = "";
            }
          } else {
            processedItem.custom_fields![index].value = field.value;
          }
        }
      });

      if (!isEqual(form.getValues(), processedItem)) {
        form.reset(processedItem);
        setRefreshKey((prev) => prev + 1);
      }
    }
  }, [isOpen, internalMode, item, isLoading, form]);

  useEffect(() => {
    if (isOpen) {
      setInternalMode(mode);
    }
  }, [isOpen, mode]);

  // Use the hook to receive shared values from other forms
  useReceiveSharedValues(form, fields);

  const handleClose = (value: boolean) => {
    if (!value) {
      form.reset();
    }
    setIsOpen(value);
    setInternalMode(mode);
  };

  const handleReset = () => {
    form.reset((item as Partial<T>) ?? {});
    setRefreshKey((prev) => prev + 1);
  };

  const handleEdit = () => {
    setInternalMode("update");
    setRefreshKey((prev) => prev + 1);
  };

  const handleSave = (
    data: Partial<T>,
    actionType: "close" | "new" | null = null
  ) => {
    if (
      document.activeElement &&
      document.activeElement.closest("form")?.id !== uniqueFormId
    ) {
      return;
    }
    dialogActionRef.current = null;
    console.log("GenericForm: Submitting data", data);
    const enhancedData = applySharedValuesToData(
      data as Record<string, unknown>,
      fields
    ) as Partial<T>;

    const normalized = normalizeFormPayload(
      enhancedData as Record<string, unknown>,
      formConfig
    ) as Partial<T> & {
      values?: { value: string }[];
    };
    console.log("normalized", normalized);
    const maybeSelectable = enhancedData as SelectSupport;
    const maybeTree = normalized as TreeSupport;

    if (
      internalMode === "update" &&
      itemId &&
      maybeTree.parent_id &&
      layoutType === "tree" &&
      maybeTree.parent_id === itemId
    ) {
      toast.error("You cannot set an item to be a parent item of itself.");
      dialogActionRef.current = null;
      return;
    }
    dialogActionRef.current = actionType;
    if (
      maybeSelectable.data_type === "select" &&
      Array.isArray(maybeSelectable.values)
    ) {
      normalized.values = maybeSelectable.values
        .filter((item) => item && item.value)
        .map((item) => ({ value: item.value }));
    }

    startTransition(async () => {
      try {
        let res;
        if (internalMode === "update" && itemId) {
          res = await (
            action as (
              itemId: number,
              payload: Partial<T>
            ) => Promise<ActionResponse<T>>
          )(itemId!, normalized);
        } else {
          res = await (
            action as (payload: Partial<T>) => Promise<ActionResponse<T>>
          )(normalized);
        }
        console.log("resres", res);
        if (res.success) {
          toast.success(res.message);
          if (onSuccess) {
            onSuccess(res);
          }
          if (dialogActionRef.current === "close") {
            handleClose(false);
          } else if (dialogActionRef.current === "new") {
            form.reset({});
          }
          if (internalMode !== "update") form.reset({});
        } else {
          toast.error(res.error || "An error occurred");
        }
      } catch (error) {
        console.error("GenericForm: Form submission error:", error);
        toast.error("An unexpected error occurred");
      }
    });
  };

  const getTitle = () => {
    const modeText =
      internalMode === "view"
        ? publicTexts.view
        : internalMode === "update"
        ? publicTexts.update
        : publicTexts.create;
    return `${modeText} ${title}`;
  };

  const handleSaveAndNew = () => {
    handleSave(form.getValues(), "new");
  };

  const handleSubmit = () => {
    handleSave(form.getValues(), "close");
  };

  const tabs =
    formConfig?.layout === "tabs" && formConfig.tabs
      ? formConfig.tabs.map((tab) => ({
          name: tab.name,
          value: tab.name,
          label: tab.label,
          content: (
            <DynamicFormTabs
              fields={tab.fields}
              mode={mode}
              item={item as Record<string, unknown> | null | undefined}
              disabled={isLoading}
              refreshKey={refreshKey}
            />
          ),
        }))
      : [];

  const contentProps = {
    mode: internalMode as "create" | "update" | "view",
    form,
    fields,
    item,
    isLoading,
    isPending,
    title,
    publicTexts,
    onReset: handleReset,
    onEdit: handleEdit,
    refreshKey,
    handleSaveAndNew,
    handleSubmit,
    tabs,
    formConfig,
    formId: uniqueFormId,
  };

  if (viewPort === "dialog") {
    return (
      <DialogComponent
        isOpen={isOpen}
        setIsOpen={handleClose}
        title={getTitle()}
        className={cn(
          "outline-0 rounded-lg sm:max-w-[500px] flex flex-col",
          UI_CONFIG.dialog.grid === 2
            ? "sm:max-w-[700px]"
            : UI_CONFIG.dialog.grid === 3 || formConfig?.layout === "tabs"
            ? "sm:max-w-[900px]"
            : "sm:max-w-[500px]"
        )}
        style={{
          minHeight: `${UI_CONFIG.dialog.min_height}px`,
        }}
      >
        <GenericFormContent
          {...contentProps}
          item={item as Record<string, unknown>}
          title={title as string}
        />
      </DialogComponent>
    );
  }

  if (viewPort === "sheet") {
    return (
      <SheetComponant
        isOpen={isOpen}
        setIsOpen={handleClose}
        title={getTitle()}
      >
        <GenericFormContent
          {...contentProps}
          item={item as Record<string, unknown>}
          title={title as string}
        />
      </SheetComponant>
    );
  }
}
`





***
